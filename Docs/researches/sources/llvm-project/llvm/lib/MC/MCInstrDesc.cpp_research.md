# Research: sources/llvm-project/llvm/lib/MC/MCInstrDesc.cpp

Source group: `group-006357-44c6dcd3c9d0`
Grouped report: `Docs/researches/groups/group-006357-44c6dcd3c9d0_research.md`

## `sources/llvm-project/llvm/lib/MC/MCInstrDesc.cpp`
`MCInstrDesc` helper methods answer control-flow and physical-register definition questions using instruction descriptor metadata plus concrete `MCInst` operands. `mayAffectControlFlow()` checks branch/call/return/indirect-branch flags or explicit/implicit PC defs; `hasImplicitDefOfPhysReg`, `hasExplicitDefOfPhysReg`, and `hasDefOfPhysReg` are reusable register-def predicates. Integration role is semantic querying for analysis/rewriters/printers; the key study point is how explicit defs and variadic def operands interact with `MCRegisterInfo` subregister equivalence.
