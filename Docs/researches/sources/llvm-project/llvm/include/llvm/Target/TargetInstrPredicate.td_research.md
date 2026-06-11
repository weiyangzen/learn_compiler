# Research: sources/llvm-project/llvm/include/llvm/Target/TargetInstrPredicate.td

Source group: `group-006240-c93aa2299af8`
Grouped report: `Docs/researches/groups/group-006240-c93aa2299af8_research.md`

## `sources/llvm-project/llvm/include/llvm/Target/TargetInstrPredicate.td`
- Purpose: declarative predicate language for instruction classification, mainly used by scheduling models and subtarget-generated predicate helpers.
- Important symbols/configuration: base `MCInstPredicate` with compositional forms `CheckAll`, `CheckAny`, `CheckNot`; operand checks (`CheckIsRegOperand`, `CheckImmOperand`, `CheckSameRegOperand`, ranges/comparisons), opcode checks (`CheckOpcode`, `CheckPseudo`), non-portable escape hatch (`CheckNonPortable`), function predicates (`TIIPredicate`, `CheckFunctionPredicate`, `CheckFunctionPredicateWithTII`), and higher-level classifiers (`InstructionEquivalenceClass`, `DepBreakingClass`, `STIPredicateDecl`, `STIPredicate`).
- Dependencies: depends on `Instruction`, `Register`, and scheduling model infrastructure. Expansion is delegated to TableGen backends/`PredicateExpander` implementations described in comments.
- Integration role: scheduling and subtarget emitters use these records to generate portable predicate code for both `MachineInstr` and `MCInst` contexts, avoiding handwritten C++ `SchedPredicate` fragments where possible.
- Risks: portability is a design goal, but `CheckNonPortable` and some pseudo/MI-only checks explicitly degrade to `false` in MCInst contexts. Users must understand which predicates can round-trip across both representations.
- Study notes: comments are unusually informative here and effectively define the execution model. The `STIPredicateDecl`/`STIPredicate` part is the bridge from pure predicates to generated subtarget helper methods.
