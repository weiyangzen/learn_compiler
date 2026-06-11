# Research: sources/llvm-project/clang/test/OpenMP/metadirective_device_kind_codegen.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/metadirective_device_kind_codegen.cpp`
- Purpose: C++ twin of the previous file, validating the same `device kind` lowering with mangled symbols and C++ front-end path.
- Important symbols/config: same pragma patterns as the C test, but checks `_Z3foov` / `_Z3barv` and C++ codegen pipeline with exceptions enabled.
- Dependencies/integration/risk: integration coverage for language-mode differences only; useful when a bug reproduces in C++ but not C.
