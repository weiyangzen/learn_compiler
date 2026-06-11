# Research: sources/llvm-project/llvm/include/llvm/IR/ConstrainedOps.def

Source group: `group-006198-c29000c69479`
Grouped report: `Docs/researches/groups/group-006198-c29000c69479_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/ConstrainedOps.def`
- Macro-definition file that enumerates constrained floating-point intrinsics and maps them to corresponding IR instructions/functions and SelectionDAG nodes.
- It uses layered macro defaults: `DAG_FUNCTION`, `INSTRUCTION`, `DAG_INSTRUCTION`, `FUNCTION`, and `CMP_INSTRUCTION` can be pre-defined by includers to generate different tables from the same source list.
- Entries encode five fields: source op/function name, original argument count, whether a rounding-mode operand exists, constrained intrinsic name, and DAG node mnemonic.
- Coverage includes arithmetic/casts (`FAdd`, `FDiv`, `FPTrunc`, `SIToFP`), compares (`experimental_constrained_fcmp`, `fcmps`), libm-like intrinsics (`sin`, `sqrt`, `pow`, `nearbyint`), and special handling for `fmuladd`.
- Integration role: this is table-like source used by multiple components to keep constrained-intrinsic mappings consistent without duplicating lists.
- Risks/study notes: being a `.def` file, correctness depends on inclusion context and macro hygiene; it undefines all helper macros at the end to avoid leakage.
