# Research: sources/llvm-project/clang/test/Driver/unsupported-outline-atomics.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/unsupported-outline-atomics.c`
Checks that `-moutline-atomics` / `-mno-outline-atomics` are warned-and-ignored on unsupported x86_64 and riscv64 targets, with no leaked `+outline-atomics` feature bits. This is specifically about option filtering before cc1/backend feature selection.
