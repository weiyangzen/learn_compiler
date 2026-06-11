# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Support/ErrorBuilder.cpp

Source group: `group-004959-747ae176ad8a`
Grouped report: `Docs/researches/groups/group-004959-747ae176ad8a_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Support/ErrorBuilder.cpp`
- Purpose: implements layered LLVM error construction with context stacking and wrapped-error flattening.
- Important symbols/config: `ErrorSeparator = " + "`, `ContextSeparator = "\n"`, `ErrorBuilder::wrap`, `context`, `build`.
- Dependencies: `ErrorBuilder.h`, LLVM error/string helpers, `assert`.
- Integration role: common error-reporting substrate used throughout JSON, registry, and analysis driver code to convert low-level errors into readable multi-line diagnostics.
- Risks: `wrap` collapses all nested errors into one combined string, losing typed error structure; first error code wins; assertions guard misuse in debug builds only.
- Study notes: `build()` reverses the stored context stack so the highest-level operation appears first, which explains the frequent chained `.context(...)` style in callers.
