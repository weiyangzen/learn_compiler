# Research: sources/llvm-project/clang/test/Index/preamble-reparse-chained.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/preamble-reparse-chained.c`
Purpose: verify reparsing with a precompiled header plus chained includes still exposes declarations from both included headers. The file itself just includes `"a.h"` and `"b.h"` and uses `A` and `B`.

Important symbols/configuration: prebuild `%t.h.pch` from `%S/Inputs/a.h`, then reparse with `-include %t.h` and explicit `-I%S/Inputs`. Dependencies are PCH inclusion, ordinary includes after the preamble, and type visibility during reparses. Risk is duplicate/missing declarations when preamble state and source includes overlap.

Study notes: checks target `TypedefDecl=A` from `a.h` and `TypedefDecl=B` from `b.h`, proving both sources survive chaining.
