# Research: sources/llvm-project/clang/test/CodeGen/AArch64/inline-asm.c

Source group: `group-005106-2229b1e8f664`
Grouped report: `Docs/researches/groups/group-005106-2229b1e8f664_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/inline-asm.c`
- Purpose: broad AArch64 inline assembly codegen coverage for operand classes, immediates, memory constraints, register variables, reduced GPR constraints, earlyclobber tying, and SME clobbers.
- Important symbols/configuration: test functions `test_generic_constraints`, `test_constraint_w`, `test_constraints_immed`, `test_constraint_S`, `test_constraint_Q`, `test_gcc_registers`, `test_tied_earlyclobber`, `test_reduced_gpr_constraints`, `test_sme_constraints`; globals `var`, `f`, `d`.
- Dependencies: plain `%clang_cc1 -emit-llvm` on `arm64-none-linux-gnu`; relies on LLVM inline asm operand encodings like `"=r,0"`, `"=r,*m"`, `"=r,S"`, `"@3Uci"`, clobbers `~{x0}`, `~{za}`, `~{zt0}`.
- Integration role: acts as a frontend regression suite for mapping GCC-style AArch64 constraints and named registers into LLVM IR, including special remapping of `r0/r1/r29/r30` to `x0/x1/fp/lr`.
- Risks: very brittle to formatting, register naming policy, or constraint canonicalization changes; comments explicitly note the scope is lvalue/rvalue and sanity of emitted LLVM, not instruction semantics.
- Study notes: good file for understanding which constraints stay target-specific in IR (`Uci`, `Ucj`, `Q`, `S`) versus those normalized earlier; SME coverage is only via clobber strings, not operand values.
