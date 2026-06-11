# Research: sources/llvm-project/clang/test/Index/skip-parsed-bodies/compile_commands.json

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/skip-parsed-bodies/compile_commands.json`
Purpose: compile database input for indexing tests around skipped function bodies. It defines three TUs (`t1.cpp`, `t2.cpp`, `t3.cpp`) with different `-DBLAH` settings, all under `-fsyntax-only -fno-ms-compatibility -fno-delayed-template-parsing`; `CHECK` asserts body-skipping changes whether declarations are indexed as full containers versus `skipped`, and whether references/diagnostics appear. Integration role: primary configuration source for `-index-compile-db`; study note: the command-line deltas are the actual test stimulus.
