# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/MachineFloatingPointPredicateUtils.cpp

Source group: `group-006281-4d1f3749a75b`
Grouped report: `Docs/researches/groups/group-006281-4d1f3749a75b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/MachineFloatingPointPredicateUtils.cpp`
- Purpose: provides MachineIR-specific specializations for shared floating-point predicate utilities.
- Important symbols: template specializations of `queryDenormalMode`, `lookThroughFAbs`, and `matchConstantFloat`.
- Dependencies: `MIPatternMatch`, `MachineRegisterInfo`, `LowLevelTypeUtils`, `MachineSSAContext`, `ConstantFP`.
- Integration role: adapts generic FP predicate reasoning to `MachineFunction`/virtual-register form, so callers can ask denormal/constant/`fabs` questions uniformly across IR layers.
- Risks: matching is intentionally narrow; only direct `G_FABS` and `G_FCONSTANT` forms are recognized here, so extra copies/casts must be handled by higher-level callers if needed.
- Study notes: this file is glue, not policy; the interesting behavior lives in the shared utility templates and the MIR matchers it delegates to.
