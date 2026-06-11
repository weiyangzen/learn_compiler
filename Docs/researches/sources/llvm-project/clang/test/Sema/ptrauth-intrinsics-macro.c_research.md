# Research: sources/llvm-project/clang/test/Sema/ptrauth-intrinsics-macro.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/ptrauth-intrinsics-macro.c`
Positive smoke test for `<ptrauth.h>` macro wrappers, both with and without `-fptrauth-intrinsics`. It exercises strip/sign/auth/blend/type/string/sign_constant helpers and shows the header’s macros type-check cleanly. Integration role is public header usability.
