# Research: sources/llvm-project/llvm/include/llvm/Support/Compiler.h

Source group: `group-006232-e67690ded611`
Grouped report: `Docs/researches/groups/group-006232-e67690ded611_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Compiler.h`
- Purpose: compiler/platform abstraction header defining feature-detection helpers, visibility/export macros, sanitizer hooks, and portability attributes used across LLVM headers and sources.
- Important symbols: `LLVM_ABI`, `LLVM_TEMPLATE_ABI`, `LLVM_LIBRARY_VISIBILITY`, `LLVM_ATTRIBUTE_*`, `LLVM_LIKELY`/`LLVM_UNLIKELY`, `LLVM_BUILTIN_UNREACHABLE`, sanitizer build macros, `LLVM_THREAD_LOCAL`, `LLVM_ENABLE_EXCEPTIONS`, packing/thread/debug helpers.
- Configuration: behavior is driven by preprocessor probes (`__has_*`, compiler IDs, build flags from `llvm-config.h`); Windows shared-library export/import handling is a major branch.
- Dependencies: `llvm/Config/llvm-config.h`, `<stddef.h>`, and optional sanitizer/MSVC headers.
- Integration role: this is one of the most central ABI-relevant headers; many public declarations rely on these macros for symbol visibility and calling semantics.
- Risks: macro interactions are subtle and platform-dependent; changing export logic or attribute spelling can break shared-library ABI, warning behavior, or toolchain support; some macros intentionally only exist when supported, so downstream code may branch on macro definition.
- Study notes: read it as policy, not utility code; the highest-value areas are visibility/export macros, sanitizer feature toggles, and debug/dump-related annotations.
