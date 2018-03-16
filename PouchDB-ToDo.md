Need to implement pouch-list attributes:
* pl-startkey
* pl-endkey
* pl-skip
* pl-limit
* pl-desc

These attributes will evaluate any valid javascript to be used as options for fetching lists from the database.

Pagination can then be implemented with custom html and javascript... but to keep things simple and do it the d-data way the following additional attributes will be added and can be used on any element:
* pl-first
* pl-next
* pl-prev
* pl-last
* pl-recordCount

These attributes will wire up click handlers on the elements they are attached to (except recordCount). Record count will populate the element with the total count of all records.

Additionally Filter and Sort Extensions for pouch need to be made that will allow filtering and sorting just like the regular d-data extensions, but for pouchdb.