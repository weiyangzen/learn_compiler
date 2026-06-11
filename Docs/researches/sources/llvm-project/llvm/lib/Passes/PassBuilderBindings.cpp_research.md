# Research: sources/llvm-project/llvm/lib/Passes/PassBuilderBindings.cpp

Source group: `group-006373-f4d78ad2b294`
Grouped report: `Docs/researches/groups/group-006373-f4d78ad2b294_research.md`

## `sources/llvm-project/llvm/lib/Passes/PassBuilderBindings.cpp`
- Purpose: exposes the new pass manager through the LLVM C API.
- Important symbols: internal `LLVMPassBuilderOptions` stores backward-compatible options; `runPasses` builds `PassBuilder`, optionally installs a custom AA pipeline before `registerFunctionAnalyses`, registers standard analyses/proxies/instrumentation, parses the requested textual pipeline, and runs it either on a module or one function.
- C API surface: `LLVMRunPasses`, `LLVMRunPassesOnFunction`, `LLVMCreatePassBuilderOptions`, setters for `VerifyEach`, `DebugLogging`, `AAPipeline`, and multiple `PipelineTuningOptions` fields, plus `LLVMDisposePassBuilderOptions`.
- Dependencies: `llvm-c/Transforms/PassBuilder.h`, `PassBuilder`, `StandardInstrumentations`, verifier, alias analysis, C binding wrapping helpers.
- Integration role: stable ABI-facing adapter from C callers into the C++ pass pipeline infrastructure.
- Risks: custom AA must be registered before `registerFunctionAnalyses` or it is silently overridden by the default AA pipeline; function-level execution still builds module-level context and uses `Fun->getParent()`, so null/invalid ownership assumptions would be fatal.
- Study notes: this file is the narrow ABI bridge; the interesting semantic behavior comes from `PassBuilder`, while this layer mainly preserves option ordering and ownership across the C boundary.
