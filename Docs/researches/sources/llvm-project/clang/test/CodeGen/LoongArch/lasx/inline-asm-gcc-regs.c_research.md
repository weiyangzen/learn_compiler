# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/lasx/inline-asm-gcc-regs.c

Source group: `group-005167-6565ce284be0`
Grouped report: `Docs/researches/groups/group-005167-6565ce284be0_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/lasx/inline-asm-gcc-regs.c`
- Purpose: positive companion test proving valid LASX explicit registers lower correctly into LLVM IR inline-asm operands.
- Important symbols/config: `test_xr0`, `test_xr7`, `test_xr15`, `test_xr31` each bind `register v32i8 a asm ("$xrN")` and force use through `asm ("" :: "f"(a));`. `CHECK` patterns assert `tail call void asm sideeffect "", "{$xrN}"(<32 x i8> undef)`.
- Dependencies: same LoongArch64/LASX vector type setup as the error test; relies on Clang’s lowering of register variables plus the `"f"` constraint for this vector register class.
- Integration role: locks down IR spelling of fixed-register operands and proves accepted registers survive optimization/codegen canonicalization at `-O2`.
- Risks: samples only boundary and a few interior registers, so it is good for regression detection but not exhaustive for the whole register file or alternate constraint letters.
- Study notes: the test is IR-shape oriented, not semantic; the empty asm is just a vehicle to materialize the register binding in emitted IR.
