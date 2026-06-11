# Research: sources/llvm-project/llvm/lib/Analysis/ModelUnderTrainingRunner.cpp

Source group: `group-006258-7b5e93ced722`
Grouped report: `Docs/researches/groups/group-006258-7b5e93ced722_research.md`

## `sources/llvm-project/llvm/lib/Analysis/ModelUnderTrainingRunner.cpp`
- Implements the “development” ML runner used when LLVM evaluates an external model artifact rather than a compiled-in/no-op policy.
- The file is compiled only under `LLVM_HAVE_TFLITE`; without that build flag this runner does not exist. `ModelUnderTrainingRunner` wraps a `TFModelEvaluator`, prepares input buffers, runs inference in `evaluateUntyped()`, and returns output tensor 0 as the decision tensor.
- `loadOutputSpecs()` is the key config parser: it loads `output_spec.json` by default, expects an array of `{tensor_spec, logging_name}`, validates tensor element types, and enforces that the first logged output matches `ExpectedDecisionName`.
- `createAndEnsureValid()` converts parsed output specs into evaluator output tensors plus `ExtraOutputsForLogging`, renaming extra tensors to their logging names when present.
- Dependencies are `TensorSpec` JSON parsing, `MemoryBuffer`, `sys::path`, `LLVMContext::emitError`, and TensorFlow Lite-backed evaluation support.
- Risks/study notes: the format is strict, only `int64`/`int32`/`float` outputs are accepted, all failures are reported as context errors, and the output-spec convention is part of the public integration contract.
