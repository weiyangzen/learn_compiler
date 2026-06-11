# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx2c-decomposition.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2c-decomposition.cpp`
Purpose: tests C++26 structured binding packs (`...an`, `...bn`) for aggregate and tuple-like decomposition. Important symbols are `big_test<T>()`, labels `A:`/`B:`, `make<A/B>()`, and pack element accesses like `an...[0]` and `bn...[0]`; checks assert bitfield write lowering and tuple-like second binding indirection. Risk: early-feature lowering is likely to move as the implementation matures.
