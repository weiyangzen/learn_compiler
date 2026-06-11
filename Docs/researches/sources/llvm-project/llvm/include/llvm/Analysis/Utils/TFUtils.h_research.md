# Research: sources/llvm-project/llvm/include/llvm/Analysis/Utils/TFUtils.h

Source group: `group-006163-537902d015ad`
Grouped report: `Docs/researches/groups/group-006163-537902d015ad_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/Utils/TFUtils.h`
- **Purpose:** Declares TFLite/SavedModel evaluation utilities for LLVM ML integrations, gated behind `LLVM_HAVE_TFLITE`.
- **Important symbols/configuration:** Entire file is conditional on `#ifdef LLVM_HAVE_TFLITE`. `TFModelEvaluator` owns an opaque `TFModelEvaluatorImpl`. Nested `EvaluationResult` owns an opaque `EvaluationResultImpl` and exposes typed/untyped tensor access. Main APIs: constructor from model path and input/output `TensorSpec`s, `evaluate()`, `getInput()`, `getUntypedInput()`, `isValid()`.
- **Dependencies:** `TensorSpec`, `LLVMContext`, JSON support, `StringMap`, vectors, smart pointers, `llvm-config.h`.
- **Integration role:** Runtime bridge for executing ML models from LLVM code, likely for advisor-driven optimization workflows or tests.
- **Risks:** Disabled entirely when TFLite support is not compiled in. `evaluate()` can invalidate the evaluator on failure. Tensor storage is raw/untyped underneath, so shape/type mismatches are caller hazards. Move construction/assignment are selectively disabled on the evaluator itself.
- **Study notes:** The API is intentionally opaque and lifecycle-oriented: initialize inputs, mutate raw buffers, call `evaluate`, consume result buffers before `EvaluationResult` destruction.
