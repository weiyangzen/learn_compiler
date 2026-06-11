# Research: sources/llvm-project/clang/test/Sema/offsetof-ucrt.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/offsetof-ucrt.c`
- Purpose: checks when `_CRT_USE_BUILTIN_OFFSETOF` is predefined and that `offsetof` resolves to `__builtin_offsetof` in MSVC-compatible modes.
- Key config: Win32 triple with and without `-fms-compatibility`.
- Integration/risk/study: small compatibility contract with UCRT headers; important because many Windows headers branch on this macro.
