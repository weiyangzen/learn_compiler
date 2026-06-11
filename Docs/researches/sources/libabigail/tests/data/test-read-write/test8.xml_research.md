# Research: sources/libabigail/tests/data/test-read-write/test8.xml

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-read-write/test8.xml`
Simple variable declaration fixture: one `char` type and global variable `foo` with mangled name `blabla`. This checks var-decl serialization of linkage metadata without surrounding functions or namespaces. Risk is losing binding/visibility/mangled-name fields on output.
