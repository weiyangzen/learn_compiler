# Research: sources/llvm-project/clang/test/Preprocessor/ptrauth_extension.c

Source group: `group-006028-27ec4e2ae61b`
Grouped report: `Docs/researches/groups/group-006028-27ec4e2ae61b_research.md`

## `sources/llvm-project/clang/test/Preprocessor/ptrauth_extension.c`
Purpose: verifies the `ptrauth_qualifier` extension/feature predicates and `__PTRAUTH__` predefined macro under different pointer-authentication modes. It distinguishes intrinsic exposure from call-signing-only behavior.

Important symbols/configuration: `__has_extension(ptrauth_qualifier)`, `__has_feature(ptrauth_qualifier)`, `__PTRAUTH__`, and the flags `-fptrauth-intrinsics` vs `-fptrauth-calls` are the central controls. Darwin-only blocks additionally require `IS_DARWIN` and `arm64e-apple-darwin`.

Dependencies/integration role: depends on frontend feature-flag plumbing rather than codegen. It validates the macro/feature surface that guarded source code can use to detect pointer-auth support.

Risks/study notes: the test makes an important distinction between “calls are authenticated” and “ptrauth qualifiers/intrinsics are exposed to source.” Darwin gating is also explicit and should not be generalized beyond what is checked here.
