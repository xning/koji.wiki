(scratch version)
Goal
====
Talk about why we should use [PostgreSQL Procedural Languages](https://www.postgresql.org/docs/current/static/xplang.html) function to replace the **readFullInheritanceRecurse** method.

## Who Calls the readFullInheritanceRecurse Method?

To simply the question, we only consider the [hub/kojihub.py](https://pagure.io/koji/blob/master/f/hub/kojihub.py) file.

The *readFullInheritanceRecurse* method is called by the *readFullInheritance* method, the latter is called by the following methods

1. readPackageList
2. readTaggedBuilds
3. readTaggedRPMS
4. readTaggedArchives
5. get_tag_groups
6. maven_tag_archives
7. get_external_repo_list
8. getBuildConfig

And at least one of the above 8 methods, is called by the following methods calls . If a method appears more than once in the following list, that means that the method calls some of the above 8 methods more than once. E.g., the *repo\_init* method, it in turn calls *readTaggedRPMS*, *readPackageList*, and *maven_tag_archives*. Hence there are 3 *repo\_init* methods in the following list.

1. pkglist_add
2. pkglist_unblock
3. readTaggedBuilds
4. readTaggedRPMS
5. readTaggedBuilds
6. grplist_add
7. grp_pkg_add
8. grp_req_add
9. readTagGroups
10. readPackageList
11. repo_init
12. repo_init
13. repo_init
14. get_notification_recipients
15. tagBuild
16. moveAllBuilds
17. moveAllBuilds
18. listTagged
19. listTaggedRPMS
20. listTaggedArchives
21. getLatestBuilds
22. getLatestRPMS
23. getLatestMavenArchives
24. listPackages
25. checkTagPackage
26. getPackageConfig
27. updateMavenBuildRootList

And *readFullInheritance* and *readFullInheritanceRecurse* prototypes are

1. def readFullInheritance(tag_id,event=None,reverse=False,stops=None,jumps=None)
2. def readFullInheritanceRecurse(tag_id,event,order,prunes,top,hist,currdepth,maxdepth,noconfig,pfilter,reverse,jumps)

From above data we can say that if *readFullInheritanceRecurse* method runs slow many methods will be impacted.

## How Does the readFullInheritanceRecurse Method Run?

If like, you can browse the *readFullInheritanceRecurse* method in [hub/kojihub.py](https://pagure.io/koji/blob/master/f/hub/kojihub.py) and see how it works. Here we just give its outline

    def readFullInheritanceRecurse(tag_id, event, order, ...):
        node = readDescendantsData(tag_id, event)
        for link in node:
            id = link['tag_id']
            order.append(link)
            readFullInheritanceRecurse(id, event, order, ...)

It's obvious that, in spite of the *readFullInheritanceRecurse* method perhaps only return a little data and we only give one *tag id*, while this *tag id* and all its descendants, each will do a *database query*.

Referencing data that [Jeffrey Dean](http://research.google.com/pubs/jeff.html) gave in his [slide](https://www.cs.cornell.edu/projects/ladis2009/talks/dean-keynote-ladis2009.pdf)(some latest like data is [here](https://people.eecs.berkeley.edu/~rcs/research/interactive_latency.html)), it should be valuable to replace the multiple database queries that need network accesses by one.



|Access Way|Latency|
|:-------|----:|
|L1 cache reference|0.5 ns|                                                                                                                                                          
|Branch mispredict|5 ns|                                                                                                                                                             
|L2 cache reference|7 ns|                                                                                                                                                            
|Mutex lock/unlock|25 ns|                                                                                                                                                            
|Main memory reference|100 ns|                                                                                                                                                       
|Compress 1K bytes with Zippy|3,000 ns|                                                                                                                                              
|Send 2K bytes over 1 Gbps network|20,000 ns|                                                                                                                                        
|Read 1 MB sequentially from memory|250,000 ns|                                                                                                                                      
|Round trip within same datacenter|500,000 ns|                                                                                                                                       
|Disk seek|10,000,000 ns|                                                                                                                                                            
|Read 1 MB sequentially from disk|20,000,000 ns|                                                                                                                                     
|Send packet CA->Netherlands->CA|150,000,000 ns|


## Can We Replace readFullInheritanceRecurse method Recursive Queries?

Is it possible to replace the main body of the *readFullInheritanceRecurse*

While only use recursive query is not enough, but the [PL/pgSQL](https://www.postgresql.org/docs/current/static/xplang.html) is power enough to implement a function to replace the *readFullInheritanceRecurse* method. I will give code soon.

## But Who Knows PL/pgSQL?

Yes, we don't know the [PL/pgSQL](https://www.postgresql.org/docs/current/static/xplang.html) much, but we are pythoners. Hence, what if we try [PL/pgPython](https://www.postgresql.org/docs/current/static/plpython.html)?
