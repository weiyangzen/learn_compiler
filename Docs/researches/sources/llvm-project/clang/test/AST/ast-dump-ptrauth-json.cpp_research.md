# Research: sources/llvm-project/clang/test/AST/ast-dump-ptrauth-json.cpp

Source group: `group-005026-d5b56ff3b986`
Grouped report: `Docs/researches/groups/group-005026-d5b56ff3b986_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-ptrauth-json.cpp`
Purpose: JSON AST regression for pointer-authentication builtin/type spelling under ptrauth-enabled targets.

Important symbols/config:
- Runs on `arm64-apple-ios` and `aarch64-linux-gnu` with `-fptrauth-calls -fptrauth-intrinsics -std=c++11 -ast-dump=json`.
- Source uses `int d = __builtin_ptrauth_type_discriminator(int());` and `int * __ptrauth(1,1,123) p;`.
- Checks assert builtin name emission and exact qualified type spelling `"int *__ptrauth(1,1,123)"`.

Dependencies/integration role:
- Depends on ptrauth feature flags, target support, and JSON AST type rendering.
- ABI-relevant because ptrauth qualifiers affect type identity/spelling exposed to tooling.

Risks/study notes:
- Narrow assertions may miss unrelated JSON shape regressions, but they are well targeted at ptrauth syntax preservation.
- Cross-target coverage here is about JSON spelling consistency under two ptrauth-capable triples.
