# Research: sources/llvm-project/clang/test/Sema/aarch64-sme-func-attrs-without-target-feature.cpp

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme-func-attrs-without-target-feature.cpp`
Purpose: checks that SME function attributes and calls require the underlying `sme`/`sme2` target features unless a per-function `target(...)` attribute supplies them.

Important symbols/configuration: negative definitions use `__arm_streaming`, `__arm_inout("za")`, `__arm_new("za")`, `__arm_locally_streaming`, and `__arm_inout("zt0")`; matching positive cases add `__attribute__((target("sme")))` or `target("sme2")`. It also tests call-site diagnostics through plain functions, function pointers, global initialization, and lambdas.

Dependencies/integration: no global `+sme` in the RUN line. The file validates both declaration-time and call-time gating.

Risks/study notes: function declarations are allowed without codegen, but definitions and calls are not. `zt0` requiring `sme2` rather than `sme` is a key distinction.
