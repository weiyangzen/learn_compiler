# Research: sources/llvm-project/clang/test/Headers/__cpuidex_conflict.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Headers/__cpuidex_conflict.c`
Purpose: regression that `<cpuid.h>` does not conflict with an existing `__cpuidex` declaration, including offload/device compiles. Integration spans MS extensions, freestanding headers, and host-aux-triple offload modes.
