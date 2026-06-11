# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/FunctionSpecialization.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/FunctionSpecialization.h`
- Purpose: declares the IPSCCP-driven function-specialization machinery, including profitability modeling, clone signatures, and update of matching call sites.
- Important symbols: `SpecMap`, `SpecSig`, `Spec`, `InstCostVisitor`, `FunctionSpecializer`; cost model tracks code-size and latency savings plus inlining bonus.
- Dependencies/integration: pulls in BFI, TTI, CodeMetrics, InlineCost, SCCP solver/lattices, cloning utilities, and size-optimization helpers; the specializer is explicitly designed to run before the inliner.
- Risks/study notes: the header shows heavy statefulness and heuristic dependence; `SpecSig::Key` plus `Args` define uniqueness, so signature stability matters. The comments are unusually rich and worth reading first because they explain intended profitability thresholds, recursion handling, and current limitations on indirect-call specialization.
