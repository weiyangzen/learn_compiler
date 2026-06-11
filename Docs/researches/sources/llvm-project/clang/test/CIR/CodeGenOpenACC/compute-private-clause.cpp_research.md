# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-private-clause.cpp

Source group: `group-005076-2bc89c4a3124`
Grouped report: `Docs/researches/groups/group-005076-2bc89c4a3124_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-private-clause.cpp`

- Purpose: CIR codegen regression test for OpenACC `private(...)` lowering across scalars, records, whole arrays, single-element sections (`[1]`), and slice syntax (`[1:1]`).
- Configuration: `// RUN:` uses `%clang_cc1 -fopenacc -emit-cir -fclangir` on `x86_64-linux-pc`, then validates exact CIR with `FileCheck`.
- Important symbols:
  - Fixture types model lifetime variations: `NoCopyConstruct`, `CopyConstruct`, `NonDefaultCtor`, `HasDtor`.
  - Generated `acc.private.recipe` symbols are the core assertions, including mangled type names and bounded-array variants such as `@privatization__Bcnt1__...`.
  - `acc_compute()` drives all cases with `#pragma acc parallel` and `#pragma acc serial`.
- Dependencies visible here:
  - CIR ops: `cir.alloca`, `cir.call`, `cir.scope`, `cir.for`, `cir.ptr_stride`, `cir.cast`, `cir.load/store`, `cir.inc/dec`.
  - OpenACC/CIR dialect ops: `acc.private`, `acc.parallel`, `acc.serial`, `acc.bounds`, `acc.get_lowerbound`, `acc.get_upperbound`, `acc.yield`.
  - ABI-relevant details show up via mangled ctor/dtor names like `_ZN14NonDefaultCtorC1Ev` and `_ZN7HasDtorD1Ev`.
- Integration role:
  - Verifies the frontend synthesizes the correct privatization recipes before attaching them to OpenACC compute constructs.
  - Confirms lifetime-sensitive lowering: default allocation for POD-like types, explicit ctor calls for `NonDefaultCtor`, and `destroy` regions for `HasDtor`.
  - Confirms bounded array privatization uses `!acc.data_bounds_ty` and iterates only the selected region.
- Risks and brittleness:
  - Extremely sensitive to CIR textual form, mangling, and op ordering; harmless refactors in recipe emission can break the test.
  - Array destroy order is asserted as reverse traversal (`upperbound - 1` down to lower bound); any change in destruction policy will fail loudly.
  - The test assumes exact bound lowering for `[1]` and `[1:1]`; off-by-one regressions are a primary target here.
- Study notes:
  - Scalar/record private recipes allocate fresh storage; copy constructors are not used for `private`, only storage/initialization logic is checked.
  - `NonDefaultCtor` array privatization emits an explicit loop that constructs each selected element.
  - `HasDtor` array privatization emits a reverse loop in `destroy`, matching normal array destruction semantics.
  - Multi-variable clauses validate aggregation of multiple `acc.private` handles into a single `acc.parallel`/`acc.serial` op.
