# Research: sources/llvm-project/clang/test/Sema/bitfield-layout.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/bitfield-layout.c`
Purpose: cross-target struct/union bit-field layout regression suite with Microsoft-ABI padding warnings in one run. Important machinery is `CHECK_SIZE/ALIGN/OFFSET` plus many structs `a`-`g14` exploring zero-width fields, `packed`, explicit `aligned`, large objects, anonymous fields, target-specific layout branches, and `__ORBIS__` differences. Integration role: anchors ABI layout decisions in Sema/AST record layout; study note: comments `#a2x` etc. support precise `checkms` note matching.
