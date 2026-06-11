# Research: sources/llvm-project/clang/test/Preprocessor/predefined-win-macros.c

Source group: `group-006028-27ec4e2ae61b`
Grouped report: `Docs/researches/groups/group-006028-27ec4e2ae61b_research.md`

## `sources/llvm-project/clang/test/Preprocessor/predefined-win-macros.c`
Purpose: validates Windows predefined macros across MSVC-compatible and MinGW environments, including architecture-specific variants. It checks both language-version-facing MSVC macros and platform identity macros.

Important symbols/configuration: MSVC-mode checks cover `_MSC_VER`, `_MSVC_LANG`, `_MSC_EXTENSIONS`, `_M_IX86`, `_M_AMD64`, `_M_ARM64`, `_M_ARM64EC`, `_WIN32`, `_WIN64`, `_MSVC_TRADITIONAL`, and the absence of GNU/GXX markers. MinGW checks invert some expectations, requiring `WIN32`, `WIN64`, `WINNT`, `__GXX_TYPEINFO_EQUALITY_INLINE`, and GNU-flavored target macros; ARM64EC MinGW also checks the hybrid x64-style macro set plus `__arm64ec__`.

Dependencies/integration role: depends on triple interpretation plus `-fms-extensions`/`-fms-compatibility` policy. This is a compatibility contract for Windows headers, build systems, and feature-detection code.

Risks/study notes: Windows target mode is highly policy-sensitive, so this file will catch regressions in MSVC emulation and ABI identity quickly. The ARM64EC blocks are especially important because they intentionally mix and suppress architecture markers.
