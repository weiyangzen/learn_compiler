# Research: sources/llvm-project/clang/lib/CodeGen/Targets/Mips.cpp

Source group: `group-004896-9646807e7226`
Grouped report: `Docs/researches/groups/group-004896-9646807e7226_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/Mips.cpp`
- Purpose: full MIPS ABI implementation for O32 and N32/N64, including aggregate coercion, padding, varargs, DWARF unwind table sizes, and many MIPS-specific function attrs.
- Important symbols: `MipsABIInfo(IsO32)`, `CoerceToIntArgs`, `HandleAggregates`, `returnAggregateInRegs`, `getPaddingType`, `classifyArgumentType`, `classifyReturnType`, `EmitVAArg`, `extendType`. `MIPSTargetCodeGenInfo` adds `long-call`, `short-call`, `mips16`, `micromips`, and interrupt attrs.
- Dependencies/integration: tightly coupled to stack-slot sizing/alignment (`MinABIStackAlignInBytes`, `StackAlignInBytes`), record ABI hooks, endian-sensitive padding, N32/N64 floating aggregate rules, Windows linker options, and DWARF register-size table initialization.
- Risks/study notes: offset accounting in `classifyArgumentType` drives padding injection and indirect-hidden-return handling, so it is central. O32 vs N32/N64 differences are pervasive: zero-sized return treatment, register/padding rules, sign-extension of 32-bit ints on 64-bit ABIs, and vararg promotion/unpromotion logic.
