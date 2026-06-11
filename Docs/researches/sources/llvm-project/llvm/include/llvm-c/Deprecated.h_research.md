# Research: sources/llvm-project/llvm/include/llvm-c/Deprecated.h

Source group: `group-006148-a3a94e61d366`
Grouped report: `Docs/researches/groups/group-006148-a3a94e61d366_research.md`

## `sources/llvm-project/llvm/include/llvm-c/Deprecated.h`
- Purpose: defines the C-compatible deprecation annotation macro used across the LLVM C API.
- Important symbols/configuration: `LLVM_ATTRIBUTE_C_DEPRECATED(decl, message)` selects between Clang message-bearing attributes, GCC deprecated attributes, MSVC `__declspec(deprecated(message))`, or a no-op fallback.
- Dependencies: relies on compiler feature detection via `__has_feature`; deliberately avoids C++-only machinery.
- Integration role: centralizes public deprecation markings so headers like `Core.h` can phase out global-context APIs and old size-limited entry points without changing call syntax.
- Risks: deprecation-message quality depends on compiler support; GCC path drops the custom message; unsupported compilers silently lose deprecation diagnostics.
- Study notes: useful as a map for API evolution because every deprecated public symbol in these headers expands through this macro.
