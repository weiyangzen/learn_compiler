# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-target-clones-aarch64.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-clones-aarch64.cpp`
- Purpose: validates AArch64 `target_clones` for overloaded free functions and template member functions, including emitted ifuncs and resolver feature tests.
- Important symbols/config: `foo_ovl(int)` gets `fp16/default` clones; `MyClass<T1,T2>::foo_tml()` variants cover primary template, partial specializations, and explicit specialization. Resolvers inspect `@__aarch64_cpu_features` and select clone symbols such as `._Mfp16` or `._Msme-f64f64Mssbs`.
- Dependencies/integration: C++ overloads/templates plus AArch64 feature-bit initialization and ifunc-based multiversioning.
- Risks: feature masks and clone suffix naming are target-specific and brittle. Study note: specializations without `target_clones` remain ordinary functions and coexist beside ifunc-enabled instantiations.
