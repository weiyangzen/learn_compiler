# Research: sources/llvm-project/clang/test/SemaCXX/pointer-forward-declared-class-conversion.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/pointer-forward-declared-class-conversion.cpp`
Tests diagnostics when converting pointers involving forward-declared classes/templates where a derived-to-base relationship is unknown, plus a const-dropping return mismatch. `B1* -> A1*` is the main incomplete-type note case. Integration is pointer conversion checking with incomplete types.
