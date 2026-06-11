# Research: sources/llvm-project/clang/test/Preprocessor/init-csky.c

Source group: `group-006024-e167001b2680`
Grouped report: `Docs/researches/groups/group-006024-e167001b2680_research.md`

## `sources/llvm-project/clang/test/Preprocessor/init-csky.c`
- Purpose: regression test for Clang predefined macros on C-SKY, including bare target, Linux target, and optional forced `__int128`.
- Important configuration: uses `-ffreestanding`, pins GNU compatibility version via `-fgnuc-version=4.2.1`, and adds a separate `-fforce-enable-int128` run.
- Important symbols/macros:
  - ABI/model: `_ILP32`, `__ILP32__`, 32-bit pointer/type widths, `__ELF__`.
  - Target identity: `__ck810__`, `__ckcore__`, `__csky__`, `__cskyabi__`, `__cskyLE__`, `__cskyle__`.
  - Linux-only OS macros: `__linux__`, `__gnu_linux__`, `__unix__`, plus legacy spellings.
  - Optional feature surfacing: `__SIZEOF_INT128__` only under forced enablement.
  - GCC-compatibility gaps are documented inline: TODOs note that Clang’s `__INT_FAST{8,16}_TYPE__` and `__UINT_FAST{8,16}_TYPE__` differ from GCC.
- Dependencies: `clang_cc1`, `FileCheck`, and GNU-version emulation knobs.
- Integration role: validates that C-SKY target info emits a stable GCC-like macro surface for freestanding and Linux builds.
- Risks:
  - The explicit TODOs mark known compatibility mismatches; downstream code comparing Clang vs GCC fast-integer typedef macros could behave differently.
  - Because this is freestanding, hostedness and library assumptions are intentionally minimal; accidental hosted macro changes would be significant.
- Study notes: this file is smaller than ARM/AArch64 but more revealing about GCC-compatibility intent, especially where Clang knowingly diverges.
