# Research: sources/llvm-project/clang/test/CodeGen/ms_struct-bitfield.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms_struct-bitfield.c`
Purpose: IR-level size checks for many `ms_struct` edge cases on x86_64 and ARM APCS. `t1`-`t13` cover zero-width fields, trailing empties, packed bitfields, and a target without bitfield-type alignment. Integration role is cross-target layout consistency; risk is target-specific divergence in Microsoft layout emulation.
