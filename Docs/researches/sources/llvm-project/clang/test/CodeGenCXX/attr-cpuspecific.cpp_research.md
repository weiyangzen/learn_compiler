# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-cpuspecific.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-cpuspecific.cpp`
- Purpose: basic member-function multiversioning test for `cpu_specific` + `cpu_dispatch`.
- Important symbols/config: `S::Func` has an `atom` body and a dispatch declaration over `ivybridge, atom`; Linux expects alias/ifunc/resolver, Windows expects a dispatcher function with `musttail` calls. Both require resolver attributes to include `disable_sanitizer_instrumentation`.
- Dependencies/integration: smaller companion to the out-of-line test, focusing on the standard resolver shape for a single method.
- Risks: only one target family and one member function; it assumes resolver attribute behavior stays stable. Useful baseline before reading more complex MV tests.
