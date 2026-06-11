# Research: sources/llvm-project/clang/test/Preprocessor/nonportable-include-with-hmap.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/nonportable-include-with-hmap.c`
Purpose: tests `-Wnonportable-include-path` interaction with header maps on case-insensitive filesystems. Important config builds a temporary `.hmap` from JSON, then includes `"Foo/Foo.h"`, `"Bar.h"`, `"Foo/Bar.h"`, and `"headers/Foo/Baz.h"`. Integration role: verifies header-map-discovered relative and absolute paths suppress or preserve warnings appropriately. Study note: path provenance matters; an absolute path in the map is not enough unless it was the actual discovery route.
