# Research: sources/llvm-project/llvm/include/llvm/ADT/GenericConvergenceVerifier.h

Source group: `group-006151-a201c39401f3`
Grouped report: `Docs/researches/groups/group-006151-a201c39401f3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/GenericConvergenceVerifier.h`
Purpose: templated verifier skeleton for convergence-control token rules, shared across LLVM IR and MIR through a `ContextT` adapter. Important state includes `Context`, `CycleInfoT`, `Tokens`, `ConvergenceKind`, `ConvOpKind`, `initialize/clear/visit/verify`, and helpers for produced/used token checking; it depends on `GenericCycleInfo` and likely other context-provided types/functions, integrating as reusable validation logic rather than a concrete pass. Risks/study notes: most behavior is only declared here, token tracking keys on defining instructions rather than token values, and correctness depends heavily on the unseen `ContextT` contract and out-of-line method implementations.
