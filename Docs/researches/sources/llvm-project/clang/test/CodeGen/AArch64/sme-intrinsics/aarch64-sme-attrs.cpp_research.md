# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/aarch64-sme-attrs.cpp

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/aarch64-sme-attrs.cpp`
- Purpose: broad attribute-propagation test for SME function declarations, definitions, function pointer types, overloads, lambdas, templates, and inline-expanded calls.
- Important symbols: `__arm_streaming`, `__arm_streaming_compatible`, `__arm_locally_streaming`, `__arm_inout("za")`, `__arm_preserves("za")`, `__arm_new("za")`, `__arm_agnostic("sme_za_state")`; typedefs for attributed function pointers; variadic template `call`.
- Dependencies/integration: compiled with `+sme`, then piped through `opt -passes=mem2reg` and `inline`; `FileCheck` asserts both function attributes and callsite-only attribute bundles.
- Risks/study notes: this is a dense regression matrix for type attribution; main study points are redeclaration inheritance, attribute placement on function types, callsite propagation after inlining, and separation between declaration attributes and the reduced attributes emitted on calls.
