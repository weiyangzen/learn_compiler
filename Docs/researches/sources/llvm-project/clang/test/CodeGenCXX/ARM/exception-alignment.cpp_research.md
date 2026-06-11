# Research: sources/llvm-project/clang/test/CodeGenCXX/ARM/exception-alignment.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ARM/exception-alignment.cpp`
ARM exception-object alignment regression for throwing a NEON vector type, contrasting EABI vs Android alignment expectations. Integration role is `__cxa_allocate_exception` object alignment for over-aligned thrown values, with target-sensitive store alignment as the main study point.
