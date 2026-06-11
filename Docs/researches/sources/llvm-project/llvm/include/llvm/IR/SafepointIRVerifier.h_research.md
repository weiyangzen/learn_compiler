# Research: sources/llvm-project/llvm/include/llvm/IR/SafepointIRVerifier.h

Source group: `group-006218-9e1e3dc24a2a`
Grouped report: `Docs/researches/groups/group-006218-9e1e3dc24a2a_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/SafepointIRVerifier.h`
- Declares the safepoint relocation verifier API: direct entrypoint `verifySafepointIR(Function&)`, legacy pass factory `createSafepointIRVerifierPass()`, and new-PM pass `SafepointIRVerifierPass` with `run(Function&, FunctionAnalysisManager&)`.
- Dependency surface is minimal (`PassManager.h` plus forward declarations); integration role is enforcing GC statepoint/relocation correctness in pass pipelines. The header states an important semantic caveat: the verifier aims for no false negatives but may report rare false positives, so treat failures as high-signal but not automatically perfect.
