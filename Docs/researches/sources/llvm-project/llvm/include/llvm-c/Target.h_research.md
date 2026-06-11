# Research: sources/llvm-project/llvm/include/llvm-c/Target.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm-c/Target.h`
- Purpose: C interface for target registration/initialization and `DataLayout`-style target data queries.
- Important symbols/config: generated per-target init declarations from `Targets.def`, `AsmPrinters.def`, `AsmParsers.def`, `Disassemblers.def`; inline “initialize all” and “initialize native” helpers; `LLVMTargetDataRef` and layout/alignment/size query functions; deprecated global-context intptr helpers plus context-aware replacements.
- Dependencies/integration: depends on `Deprecated.h`, `Types.h`, `Visibility.h`, and `llvm-config.h`; foundational for codegen, JIT setup, and ABI-sensitive size/layout computations.
- Risks/study notes: availability of native-target helpers is compile-time-configured via macros like `LLVM_NATIVE_TARGET`; callers must handle failure when support is not built in. The header exposes both current and deprecated APIs, signaling active migration around context usage.
