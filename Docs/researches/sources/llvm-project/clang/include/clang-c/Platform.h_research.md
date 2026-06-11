# Research: sources/llvm-project/clang/include/clang-c/Platform.h

Source group: `group-004761-3e51f2982bb0`
Grouped report: `Docs/researches/groups/group-004761-3e51f2982bb0_research.md`

## `sources/llvm-project/clang/include/clang-c/Platform.h`
Purpose: minimal portability layer for the C API’s symbol visibility and deprecation annotations.

Important symbols/configuration:
- `CINDEX_LINKAGE` resolves to `__declspec(dllexport/dllimport)` on Windows/Cygwin when exports are enabled, `__attribute__((visibility("default")))` on GCC-like platforms, or empty otherwise.
- `CINDEX_EXPORTS` is enabled unless `CINDEX_NO_EXPORTS` is set.
- `_CINDEX_LIB_` selects export vs import on Windows builds.
- `CINDEX_DEPRECATED` maps to GCC or MSVC deprecation attributes.

Dependencies:
- Only depends on `clang-c/ExternC.h` for C linkage wrappers.

Integration role:
- Included by public C headers such as `Index.h` and `Rewrite.h`; centralizes ABI/export decoration so declarations stay uniform across the C API surface.

Risks:
- Build-system defines (`CINDEX_NO_EXPORTS`, `_CINDEX_LIB_`) directly affect binary visibility/import semantics; misconfiguration can produce missing exports or wrong import attributes.
- This file is ABI-tooling relevant because every public function declaration depends on these macros.

Study notes:
- Small but foundational: if `libclang` linkage issues appear, this header is one of the first places to inspect.
- The logic is intentionally preprocessor-only; no runtime behavior exists here.
