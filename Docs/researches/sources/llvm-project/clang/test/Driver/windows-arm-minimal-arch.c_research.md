# Research: sources/llvm-project/clang/test/Driver/windows-arm-minimal-arch.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/windows-arm-minimal-arch.c`
Negative test that a too-old ARM/Thumb architecture for Windows (`thumbv5`, `arm10tdmi`) is rejected with an unsupported-architecture diagnostic. This protects Windows ARM minimum-arch gating.
