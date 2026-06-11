# Research: sources/llvm-project/llvm/lib/CodeGen/ProcessImplicitDefs.cpp

Source group: `group-006298-b9396a13bf40`
Grouped report: `Docs/researches/groups/group-006298-b9396a13bf40_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ProcessImplicitDefs.cpp`
- Purpose: canonicalizes `IMPLICIT_DEF` in SSA machine IR by pushing undef semantics to uses and recursively collapsing trivially-derived instructions into more `IMPLICIT_DEF`s.
- Important symbols/config: `ProcessImplicitDefs::processImplicitDef`, `canTurnIntoImplicitDef`, and `WorkList`. Convertible users are restricted to copy-like ops, `INSERT_SUBREG`, `REG_SEQUENCE`, and `PHI` with no real register reads.
- Dependencies/integration: uses `MachineRegisterInfo` use walks, `TargetInstrInfo` for `TargetOpcode::IMPLICIT_DEF`, and `TargetRegisterInfo` overlap/subregister queries for physreg handling. Pass requires `IsSSA` and preserves CFG plus AA wrapper.
- Risks/study notes: virtual-register handling is aggressive and erases the original def after marking all uses `<undef>`; physreg handling is heuristic and local, scanning forward only within a block with `SearchLimit = 35`, so unresolved long-range cases remain; physreg uses wider than the implicit-def register abort transformation for safety.
