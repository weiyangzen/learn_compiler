# Research: sources/llvm-project/llvm/lib/IR/ConvergenceVerifier.cpp

Source group: `group-006346-0470cd8178ac`
Grouped report: `Docs/researches/groups/group-006346-0470cd8178ac_research.md`

## `sources/llvm-project/llvm/lib/IR/ConvergenceVerifier.cpp`

- Purpose: LLVM-IR specialization of the generic convergence verifier for SSA form. It classifies convergence intrinsics, validates `convergencectrl` operand bundles on calls, and answers convergence-related queries used by the generic verifier.
- Important symbols/configuration:
  - `GenericConvergenceVerifier<SSAContext>::getConvOp` maps intrinsics to `CONV_ANCHOR`, `CONV_ENTRY`, `CONV_LOOP`, or `CONV_NONE`.
  - `findAndCheckConvergenceTokenUsed` enforces:
    - at most one `convergencectrl` bundle per call,
    - exactly one token-typed input in that bundle,
    - token producer must be an instruction calling a convergence intrinsic.
  - `isInsideConvergentFunction` checks `Function::isConvergent()`.
  - `isConvergent` checks `CallBase::isConvergent()`.
  - `Tokens[&I] = Def` records validated token-def/use relations for the generic verifier.
- Dependencies:
  - `GenericConvergenceVerifierImpl.h` provides the framework and diagnostics helpers like `CheckOrNull`.
  - Works over `SSAContext`, `Instruction`, `CallBase`, intrinsic IDs, and function convergence attributes.
  - Includes dominator support via headers, implying the generic implementation likely performs CFG/dominance reasoning.
- Integration role:
  - This file is thin adapter glue: it plugs LLVM IR instruction semantics into a reusable verifier template.
  - It guards correctness of convergence-control token usage, which matters for GPU/SIMT-style control semantics and any pass relying on valid convergence annotations.
- Risks:
  - Only calls can produce or consume relevant convergence state here; malformed non-call token usage is rejected.
  - `checkConvergenceTokenProduced` is empty in this specialization, so token-production validation is deferred to `getConvOp`/use-site checks and generic logic.
  - Validation is bundle-structure-sensitive; transformations rewriting operand bundles must preserve exact token form.
- Study notes:
  - Read this together with `GenericConvergenceVerifierImpl.h`; this file mostly supplies policy hooks.
  - The main local logic worth studying is the operand-bundle validation path in `findAndCheckConvergenceTokenUsed`.
  - The verifier’s IR model is intentionally narrow: convergence is represented as specific intrinsics plus a named operand bundle on calls.
