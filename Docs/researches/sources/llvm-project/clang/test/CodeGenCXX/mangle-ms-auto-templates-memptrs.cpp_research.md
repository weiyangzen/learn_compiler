# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-auto-templates-memptrs.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-auto-templates-memptrs.cpp`
Purpose: checks post-19.14 MSVC-style mangling for `auto` NTTP member pointers. `AutoParmTemplate` and `AutoFunc` are instantiated with `&S::f`, `&M::f`, `&V::f`, `&S::a`, `&M::a`, and `&V::a` to cover single, multiple, and virtual inheritance. Integration role: ensures member-pointer structure is explicitly encoded in newer compatibility modes while preserving old spellings under `BEFORE`. Risk: inheritance-model details are ABI-critical and version-gated here.
