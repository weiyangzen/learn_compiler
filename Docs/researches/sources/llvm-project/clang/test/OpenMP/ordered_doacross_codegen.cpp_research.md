# Research: sources/llvm-project/clang/test/OpenMP/ordered_doacross_codegen.cpp

Source group: `group-005893-af1cf7b2df09`
Grouped report: `Docs/researches/groups/group-005893-af1cf7b2df09_research.md`

## `sources/llvm-project/clang/test/OpenMP/ordered_doacross_codegen.cpp`
- Purpose: C++ codegen companion to the C test, extending coverage to exceptions, nested/collapsed loops, reverse iteration, templates, and 2-D ordered dependencies.
- Important configuration: `RUN` lines cover normal and IRBuilder OpenMP lowering, PCH reuse, exceptions enabled (`-fexceptions -fcxx-exceptions`), plus `-fopenmp-simd` negative coverage.
- Important symbols: `bar()` checks `ordered(2)` setup/finalization in `parallel for` and `collapse(2)` cases; `main()` checks 1-D `depend(source/sink)` lowering with `invoke`; `main1()` checks descending-loop counter math; `TestStruct<T>` constructor checks 2-D `ordered(2)` with `depend(sink : j, i - 2)` and `depend(sink : j - 1, i)`.
- Dependencies: Same Clang/LLVM/FileCheck/libomp stack as the C test, but also C++ EH lowering because calls to `foo`, `bar`, and template methods are expected as `invoke`.
- Integration role: Verifies that ordered-doacross lowering survives C++-specific front-end features and computes counters correctly for collapsed and non-unit/non-forward iteration spaces.
- Risks: High brittleness from exception IR shape and multi-dimensional counter ordering. The template constructor also couples checks to member access lowering (`i` through `this`/references).
- Study notes: This file is useful for understanding how Clang linearizes loop coordinates into `CNT` arrays. `main1()` shows descending loops use upper-bound-relative arithmetic, while `TestStruct` shows 2-D dependence vectors stored element-by-element before `wait/post`.
