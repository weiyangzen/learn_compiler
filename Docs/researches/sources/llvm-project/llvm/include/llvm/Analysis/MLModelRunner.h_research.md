# Research: sources/llvm-project/llvm/include/llvm/Analysis/MLModelRunner.h

Source group: `group-006160-c356e51f86f6`
Grouped report: `Docs/researches/groups/group-006160-c356e51f86f6_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/MLModelRunner.h`
- Purpose: minimal abstraction for evaluating ML models from LLVM analyses/passes using tensor-shaped inputs.
- Important symbols: `MLModelRunner`, `evaluate<T>()`, `getTensor<T>()`, `getTensorUntyped`, `setUpBufferForTensor`, `switchContext`, and `Kind` (`Release`, `Development`, `NoOp`, `Interactive`).
- Dependencies: uses `TensorSpec`, `PassManager` types, and `LLVMContext`; tensor storage is raw `void *` plus owned backing buffers.
- Integration role: provides the common interface consumed by ML-driven analyses such as inlining; subclasses only implement `evaluateUntyped()`.
- Risks/study notes: the API relies on unchecked `reinterpret_cast`, so feature ordering/type/shape consistency is an ABI contract rather than a type-safe one; `OwnedBuffers` is declared as `std::vector<std::vector<char *>>`, which is unusual enough to verify in implementation or generated docs because buffer-size math is central here.
