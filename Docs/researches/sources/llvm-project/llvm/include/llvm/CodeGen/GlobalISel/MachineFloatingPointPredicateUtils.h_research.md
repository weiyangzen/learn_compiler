# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/MachineFloatingPointPredicateUtils.h

Source group: `group-006172-3f4f8428603e`
Grouped report: `Docs/researches/groups/group-006172-3f4f8428603e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/MachineFloatingPointPredicateUtils.h`
- Purpose: adapts generic floating-point predicate reasoning utilities to Machine IR by instantiating them over `MachineSSAContext`.
- Important symbols: `MachineFloatingPointPredicateUtils` typedef, explicit specializations for `queryDenormalMode`, `lookThroughFAbs`, and `matchConstantFloat`, plus inline helper `fcmpImpliesClass`.
- Dependencies: `MachineSSAContext` and `GenericFloatingPointPredicateUtils`. It also references `MachineFunction`, `Register`, `CmpInst::Predicate`, `APFloat`, `DenormalMode`, and `FPClassTest`.
- Integration role: gives MIR-level analyses a way to infer FP class information from `fcmp`-style predicates, optionally looking through sign/abs-related structure in the source.
- Risks: only a thin declaration layer is visible here; correctness lives in the specialized implementations. The helper exposes exact vs less-exact reasoning tradeoffs in the comments, so consumers need to understand implication strength.
- Study notes: treat this as a bridge header. The key takeaway is that LLVM reuses a generic FP predicate engine across IR layers by swapping in an SSA context abstraction.
