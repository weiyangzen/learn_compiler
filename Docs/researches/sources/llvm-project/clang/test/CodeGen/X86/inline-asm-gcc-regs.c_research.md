# Research: sources/llvm-project/clang/test/CodeGen/X86/inline-asm-gcc-regs.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/inline-asm-gcc-regs.c`
Purpose: checks how Clang lowers GCC-style fixed-register locals used as inline-asm inputs on `x86_64`. Each `test_r15`..`test_r31` binds `register int a asm("rN")` and verifies the emitted asm constraint string preserves that exact register name. Dependencies are only Clang inline-asm parsing and LLVM IR `asm sideeffect` emission. Risk/study note: these names are unusual on x86_64, so this is mainly guarding Clang’s register-name plumbing rather than hardware-valid register allocation semantics.
