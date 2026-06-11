# Research: sources/llvm-project/clang/test/CIR/CodeGen/no-odr-use.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/no-odr-use.cpp`
Purpose: covers non-ODR use of constexpr/static data in C++11 vs C++20, including constant aggregates, pointer-to-member arrays, and member-function pointer arrays.  
Important symbols/configuration: private constant globals for `A a`, `PR42276::State::m`, and `dms`; separate check prefixes for `CXX11` vs `CXX2A`; CIR uses `cir.get_global`, `cir.get_member`, `cir.get_element`, and `cir.copy`.  
Dependencies/integration role: validates when constants are materialized as private backing globals versus direct inline use, and how language-version rules change linkage (`.const` private copies in C++11 vs `linkonce_odr`/direct symbols in C++20).  
Risks/study notes: important ABI-sensitive pieces are member-pointer encodings and symbol/linkage selection by standard mode; the file also documents emission-order differences between CIR and OGCG.
