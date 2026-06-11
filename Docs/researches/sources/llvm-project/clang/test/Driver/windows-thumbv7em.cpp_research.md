# Research: sources/llvm-project/clang/test/Driver/windows-thumbv7em.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/windows-thumbv7em.cpp`
Checks Windows EABI COFF architecture selection from `-mcpu=` on generic thumb targets: Cortex-M7 resolves to supported `thumbv7em`, Cortex-M1 resolves to unsupported `thumbv6m`. Integration role is CPU-to-triple mapping validation.
