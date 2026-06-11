# Research: sources/llvm-project/llvm/include/llvm/IR/ConvergenceVerifier.h

Source group: `group-006198-c29000c69479`
Grouped report: `Docs/researches/groups/group-006198-c29000c69479_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/ConvergenceVerifier.h`
- Declares the LLVM IR specialization of a generic convergence verifier.
- The entire public API is `using ConvergenceVerifier = GenericConvergenceVerifier<SSAContext>;`.
- Dependencies are intentionally narrow: `ADT/GenericConvergenceVerifier.h` provides the generic algorithm and `IR/SSAContext.h` provides the LLVM IR-specific graph/SSA context.
- Integration role: gives LLVM IR users a concrete verifier type without re-exposing the template parameters everywhere.
- Risks/study notes: no policy is defined here; semantics and diagnostics live in the generic verifier and `SSAContext`, so this header is mainly a type alias boundary.
