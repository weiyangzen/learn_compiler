# Research: sources/llvm-project/clang/test/Sema/flexible-array-init.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/flexible-array-init.c`
Pedantic test for flexible-array-member initialization, mostly distinguishing file-scope GNU extension acceptance from local-scope rejection. `struct one/foo/bar/polygon/PR8217a/PR10648` and related globals exercise brace vs designator initialization, nesting restrictions, and compound literals. Integration role is initializer legality and extension-warning behavior.
