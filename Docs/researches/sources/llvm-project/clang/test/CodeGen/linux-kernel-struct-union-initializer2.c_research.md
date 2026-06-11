# Research: sources/llvm-project/clang/test/CodeGen/linux-kernel-struct-union-initializer2.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/linux-kernel-struct-union-initializer2.c`
Purpose: companion test for non-constant initializers involving unions/structs with internal or trailing padding and bitfields. Functions `test1`-`test6` check explicit stores plus targeted `llvm.memset` only over padding regions. Dependencies are x86_64 GNU11 layout and generated check lines. Integration role: protects non-constant aggregate-init lowering where padding must still be deterministically zeroed. Risk: bitfield packing in `S2` and packed `S5` are especially layout-sensitive.
