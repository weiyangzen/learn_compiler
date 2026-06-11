# Research: sources/llvm-project/clang/test/Driver/fopenmp.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fopenmp.c`
Large cross-platform driver matrix for `-fopenmp`, runtime selection (`libomp`, `libgomp`, `libiomp5`), cc1 enablement, linker library choice, static linking, `-nostdlib`, Windows `clang_cl` forms, and `-fopenmp-enable-irbuilder`. Important symbols are the `CHECK-CC1-*`, `CHECK-LD-*`, and `CHECK-LD-ANY*` prefixes; integration role is high because it spans driver parsing, target defaults, linker arguments, runtime ABI names, and option precedence, with main risk in target/runtime-specific regressions.
