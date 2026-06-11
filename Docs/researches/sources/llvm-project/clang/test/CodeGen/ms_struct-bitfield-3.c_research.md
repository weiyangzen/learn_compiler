# Research: sources/llvm-project/clang/test/CodeGen/ms_struct-bitfield-3.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms_struct-bitfield-3.c`
Purpose: i386-specific `__ms_struct__` layout regression. `struct_0`, `struct_1`, and `struct ten` verify sizes for mixed integral bitfields and `long long` bitfields. Integration role is 32-bit target layout behavior; risk is architecture-dependent packing changes.
