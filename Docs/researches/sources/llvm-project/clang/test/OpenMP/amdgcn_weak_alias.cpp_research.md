# Research: sources/llvm-project/clang/test/OpenMP/amdgcn_weak_alias.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgcn_weak_alias.cpp`
Purpose: C++ analogue of the alias test, adding overloads and mangled-name aliasing. Important symbols are `__One`, `__Two`, `__Three`, `__Four` with integer/float overloads and `constexpr` functions; checks verify mangled weak aliases on host, and only declare-target aliases on device with hidden visibility. Dependencies are C++ mangling, alias attributes, constexpr/linkonce behavior, and OpenMP declare-target filtering. Risk/study note: overloaded aliases are especially sensitive because the alias string must match the mangled target exactly.
