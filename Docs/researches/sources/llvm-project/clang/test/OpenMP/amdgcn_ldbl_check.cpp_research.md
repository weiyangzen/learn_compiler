# Research: sources/llvm-project/clang/test/OpenMP/amdgcn_ldbl_check.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgcn_ldbl_check.cpp`
Purpose: regression test that offload compilation from MinGW host to AMDGCN device accepts a user-defined literal path involving `long double`. Important symbols are literal operator `operator"" _X(long double)`, `main()`, and target region arithmetic on `a`. Dependencies are host/device type compatibility checks, especially long-double handling across differing ABIs. Risk/study note: no IR checks; success is clean parsing/semantic acceptance.
