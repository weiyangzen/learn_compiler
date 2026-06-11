# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_64-arguments-win32.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-arguments-win32.c`
Purpose: Verify x64 Windows ABI signature details for small integer extensions and complex types. Important symbols/config: `f1`-`f4` small integer args without sign/zero extension, `_Complex float/double` in `f5`-`f8`. Dependencies/integration: checks direct `i8/i16` parameters, `_Complex float` coerced to `i64`, `_Complex double` indirect or sret. Risks/study notes: useful because Win64 differs from SysV in both extension and complex handling.
