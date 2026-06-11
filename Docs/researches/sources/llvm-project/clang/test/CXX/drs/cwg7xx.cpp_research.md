# Research: sources/llvm-project/clang/test/CXX/drs/cwg7xx.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg7xx.cpp`
- Multi-standard `-verify` regression for CWG 705/712/713/727/730/743/777/794 using the Itanium ABI triple. It probes unqualified lookup (`cwg705::f`), local-class access to enclosing locals (`cwg712`), builtin cv-traits on function types (`__is_const`, `__is_volatile`), placement rules for explicit / partial member template specializations (`cwg727`), `decltype`-based member access, parameter packs, and pointer-to-member conversions.
- Important symbols are the many labeled declarations (`#cwg727-*`, `#cwg712-*`) consumed by `expected-note` diagnostics, plus version gates such as `since-cxx11` / `cxx14`. Integration is purely with Clang’s parser/sema test harness; main risks are intentional `FIXME` gaps documenting missing or unstable diagnostics, especially around local-class captures and duplicate member specializations.
