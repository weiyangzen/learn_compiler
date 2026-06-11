# Research: sources/llvm-project/clang/test/Sema/builtins-microsoft-arm64.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-microsoft-arm64.c`
Purpose: validate Microsoft ARM64 intrinsic spellings from `<intrin.h>` under MS-compat mode. Important symbols are `__break`, `__hlt`, `__getReg`, `_ReadStatusReg`, `_WriteStatusReg`, and `__sys`, with tests for constant-integer requirements, numeric ranges, and one noted superfluous return value on `__sys`. Dependencies/config: `arm64-windows`, `-fms-compatibility`, `-ffreestanding`. Study note: this is compatibility-layer coverage, ensuring Clang’s builtin surface matches MSVC header expectations closely enough for Windows ARM64 code.
