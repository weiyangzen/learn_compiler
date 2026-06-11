# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-cpuspecific-outoflinedefs.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-cpuspecific-outoflinedefs.cpp`
- Purpose: validates multiversion member functions declared in-class and defined out-of-line with `cpu_specific`/`cpu_dispatch`, across Linux ifunc and Windows resolver-call models.
- Important symbols/config: `OutOfLineDefs::foo` has arities 1/2/3 with variants for `atom`, `ivybridge`, `sandybridge`; Linux checks alias + `ifunc` + resolver symbols, Windows checks dispatcher bodies using `musttail` calls. The inline definition of `foo(int,int,int)` serves as the fallback `.O` body.
- Dependencies/integration: exercises C++ overload resolution, out-of-line member definitions, target multiversioning, symbol naming per ABI, and resolver generation.
- Risks: highly ABI-specific and fragile to resolver-selection order changes. Good reference for how Clang names fallback/specific variants (`.O`, `.S`, `.R`) and when inline definitions become linkonce fallbacks.
