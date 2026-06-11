# Research: sources/llvm-project/clang/lib/Frontend/FrontendOptions.cpp

Source group: `group-004917-d7a2fa3c8cef`
Grouped report: `Docs/researches/groups/group-004917-d7a2fa3c8cef_research.md`

## `sources/llvm-project/clang/lib/Frontend/FrontendOptions.cpp`
- Purpose: maps filename extensions to `InputKind`.
- Important symbols: `FrontendOptions::getInputKindForExtension` uses `llvm::StringSwitch` to classify source, preprocessed source, AST/PCM, LLVM IR, HLSL, CIR, CUDA/HIP/OpenCL, and Objective-C/C++ variants.
- Dependencies: `InputKind`, `Language`, and `LangStandard` enums/types.
- Integration role: this is a small but central policy point for driver/frontend input classification before the larger action pipeline runs.
- Risks and study notes: unknown extensions fall back to `Language::Unknown`; `.cppm` is treated as C++ source rather than a special module format here, so module semantics are decided later by options, not extension alone.
