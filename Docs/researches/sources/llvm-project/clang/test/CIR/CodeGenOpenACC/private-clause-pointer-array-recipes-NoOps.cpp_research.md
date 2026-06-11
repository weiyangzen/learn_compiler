# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/private-clause-pointer-array-recipes-NoOps.cpp

Source group: `group-005088-ed9cb1c13db2`
Grouped report: `Docs/researches/groups/group-005088-ed9cb1c13db2_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/private-clause-pointer-array-recipes-NoOps.cpp`
- Purpose: regression test for Clang CIR OpenACC lowering of `private(...)` on pointer-to-array shapes and arrays-of-pointers when the element type is `NoOps`.
- Configuration: the `RUN:` line drives `clang_cc1` with `-fopenacc -emit-cir -fclangir` and validates emitted CIR with `FileCheck`; this is a codegen test, not a runtime test.
- Important symbols: `struct NoOps { int i = 0; };`, templated `do_things`, and the concrete instantiation via `use(A, B)`. The checked symbols are `acc.private.recipe` functions such as `@privatization__BcntN__...`.
- Dependencies and IR features: heavy reliance on CIR/OpenACC ops including `acc.get_lowerbound/get_upperbound`, `cir.alloca`, `cir.ptr_stride`, `cir.cast array_to_ptrdecay`, `cir.for`, `cir.do`, and synthesized constructor calls `_ZN5NoOpsC1Ev`.
- Integration role: exercises recipe generation for many storage shapes: `T*`, `T**`, `T***`, fixed arrays of pointers, pointers to fixed arrays, and combinations of bounded clauses like `[B][A:B]`. It verifies both pointer-topology setup and element initialization for array-backed privates.
- Risks: very brittle to CIR naming, alignment, ABI size assumptions (`4`, `8`, `20`, `40`), and loop structure changes. The long repeated `CHECK-NEXT` chains make intended invariants harder to isolate.
- Study notes: the core pattern is recursive privatization: allocate the top-level private object, allocate backing storage for the deepest materialized dimension, then stitch intermediate pointer layers with `ptr_stride`. Array cases add `array_to_ptrdecay`; `NoOps` still triggers constructor calls because default initialization is materialized in CIR.
