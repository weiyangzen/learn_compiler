# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-target-version.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-version.cpp`
- Purpose: comprehensive AArch64 `target_version` test for free functions and class members, including cases where only one non-default version exists and thus no resolver should be emitted.
- Important symbols/config: `foo(int)`, `foo()`, and `MyClass::goo(int)` are full MV families; `unused_with_*` methods probe when Clang emits only a versioned symbol versus a resolver plus default. Resolvers query `@__aarch64_cpu_features` and return clone names like `._Mcrc`, `._Mdotprod`, `._Msve`.
- Dependencies/integration: declaration merging, implicit/default-version inference, and resolver generation thresholds.
- Risks: many subtle declaration-order cases; useful for understanding when a default declaration alone is enough to suppress or require a resolver. This is one of the best policy references for AArch64 target-version semantics.
