# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-private-clause.cpp

Source group: `group-005071-db68d21285a4`
Grouped report: `Docs/researches/groups/group-005071-db68d21285a4_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-private-clause.cpp`

Purpose: regression test for Clang CIR OpenACC lowering of `private(...)` on combined `parallel loop` and `serial loop` constructs, across scalars, class types, full arrays, and bounded array sections.

- Configuration: `RUN` invokes `clang_cc1` with `-fopenacc -emit-cir -fclangir` and validates stdout with `FileCheck`. This is a CIR codegen test, not a runtime test.
- Important symbols:
  - Marker types: `NoCopyConstruct`, `CopyConstruct`, `NonDefaultCtor`, `HasDtor` encode construction/destruction edge cases.
  - `acc_combined()` declares one instance and one 5-element array for each category, then applies many `#pragma acc ... private(...)` forms.
  - Expected recipes include `acc.private.recipe @privatization__...` and bounded forms like `@privatization__Bcnt1__...`.
- Dependencies visible in checks:
  - CIR ops: `cir.alloca`, `cir.call`, `cir.scope`, `cir.for`, `cir.cast array_to_ptrdecay`, `cir.ptr_stride`, `cir.inc`, `cir.dec`.
  - OpenACC/CIR ops: `acc.private`, `acc.private.recipe`, `acc.loop`, `acc.parallel`, `acc.serial`, `acc.bounds`, `acc.get_lowerbound`, `acc.get_upperbound`.
  - ABI-sensitive constructor/destructor symbol names: `_ZN14NonDefaultCtorC1Ev`, `_ZN7HasDtorD1Ev`.
- Integration role:
  - Verifies recipe synthesis for trivial/private storage, constructor-based init, destructor-based teardown, and per-element init/destroy for bounded array sections.
  - Verifies clause attachment onto combined regions, including multiple private variables in one directive.
- Risks / brittleness:
  - Checks are tightly coupled to exact CIR op ordering, recipe naming, and mangled symbol names.
  - Array-section coverage is specific to one bound count (`Bcnt1`) and fixed extent `5`; behavior outside these shapes is not covered here.
  - Semantics are validated structurally only; there is no execution check.
- Study notes:
  - Scalars and trivially handled records only require `cir.alloca`.
  - `NonDefaultCtor` adds explicit constructor calls; arrays of it generate a loop over `acc.data_bounds_ty`.
  - `HasDtor` adds a `destroy` region; arrays destroy in reverse order via decrementing loop.
  - Both `arr[1]` and `arr[1:1]` forms are exercised, showing how `acc.bounds` is materialized for implicit extent vs explicit extent.
