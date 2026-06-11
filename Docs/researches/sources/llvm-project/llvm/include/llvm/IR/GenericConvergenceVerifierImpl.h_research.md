# Research: sources/llvm-project/llvm/include/llvm/IR/GenericConvergenceVerifierImpl.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/GenericConvergenceVerifierImpl.h`
Purpose: template implementation of the verifier for static convergence-control-token rules, shared between IR and MIR specializations.

Important symbols/configuration: defines local `Check`/`CheckOrNull` macros for fail-fast reporting. `visit()` methods inspect convergence intrinsics/operations, enforce placement/token-use rules, and classify functions as controlled vs uncontrolled convergence. `verify()` performs dominance-based liveness/nesting checks over reverse post-order CFG traversal, using locally computed `CycleInfo` and per-block live-token stacks. `CycleHearts` tracks unique loop-token uses for reducible cycles.

Dependencies/integration: depends on `GenericConvergenceVerifier`, postorder traversal, `IntrinsicInst`, dominance, cycle info, and a context specialization that provides printing/query hooks.

Risks: correctness depends on subtle dominance and cycle semantics, especially for loop tokens used outside the defining cycle. The verifier rejects mixing controlled and uncontrolled convergence in one function. Because this is template implementation code, inclusion discipline matters; the header explicitly warns not to include it casually.

Study notes: the central model is “tokens form well-nested regions validated via dominance plus cycle-heart rules,” not just simple def-use checking.
