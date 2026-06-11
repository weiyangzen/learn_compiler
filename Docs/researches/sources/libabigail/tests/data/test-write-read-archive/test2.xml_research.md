# Research: sources/libabigail/tests/data/test-write-read-archive/test2.xml

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-write-read-archive/test2.xml`
More complex archive fixture spanning multiple namespaces (`foo`, `bar`, `baz::barbaz`) plus one global `char`. It tests nested scope ordering and coexistence of global and namespaced types. Risk is reader/writer reordering or flattening namespaces incorrectly.
