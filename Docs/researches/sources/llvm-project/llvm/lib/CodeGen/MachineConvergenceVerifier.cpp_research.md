# Research: sources/llvm-project/llvm/lib/CodeGen/MachineConvergenceVerifier.cpp

Source group: `group-006289-608d39e80ddc`
Grouped report: `Docs/researches/groups/group-006289-608d39e80ddc_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineConvergenceVerifier.cpp`
- Purpose: supplies `MachineSSAContext` specializations for the generic convergence verifier over machine IR.
- Important symbols/config: specialization of `GenericConvergenceVerifier<MachineSSAContext>`; maps `TargetOpcode::CONVERGENCECTRL_ENTRY/ANCHOR/LOOP` to convergence op kinds; records token uses in `Tokens`.
- Dependencies: uses `MachineRegisterInfo`, `MachineSSAContext`, and the generic IR-side verifier implementation.
- Integration role: validates that convergence-control tokens are explicitly defined, uniquely defined, consumed only by convergent instructions, and that an instruction uses at most one such token.
- Risks: `isInsideConvergentFunction()` always returns `true` because `MachineFunction` lacks a convergent-function property, so function-level convergence context is not checked here.
- Study notes: token discovery is purely register-definition based (`getUniqueVRegDef`), so malformed non-unique token defs are rejected early by verifier checks.
