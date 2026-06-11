# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/private-clause-array-recipes-CtorDtor.cpp

Source group: `group-005087-33ad5874d035`
Grouped report: `Docs/researches/groups/group-005087-33ad5874d035_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/private-clause-array-recipes-CtorDtor.cpp`
Purpose: CIR/FileCheck regression for OpenACC `private` lowering on fixed-size arrays of a non-trivial element type. It verifies that privatization recipes both allocate storage and emit constructor/destructor walks for sliced and full-array privatization across 1D, 2D, and 3D arrays.

Important symbols/configuration: `CtorDtor` declares user-provided ctor/copy-ctor/dtor, forcing non-trivial initialization and teardown; `do_things<T>(unsigned A, unsigned B)` instantiates `T OneArr[5]`, `T TwoArr[5][5]`, `T ThreeArr[5][5][5]`; the `// RUN:` line drives `clang_cc1 -fopenacc -emit-cir -fclangir` and pipes to `FileCheck`; recipe names encode bound-count and type mangling such as `@privatization__Bcnt1__ZTSA5_8CtorDtor`.

Dependencies/integration role: depends on OpenACC parsing/lowering, CIR ops (`cir.alloca`, `cir.ptr_stride`, `cir.for`, `cir.do`, `cir.call`), ACC ops (`acc.private.recipe`, `acc.get_lowerbound`, `acc.get_upperbound`, `acc.yield`), and Itanium-mangled ctor/dtor entrypoints `_ZN8CtorDtorC1Ev` / `_ZN8CtorDtorD1Ev`. It exercises the compiler’s recipe builder, not runtime behavior.

Risks: this is structurally brittle by design. Small CIR canonicalization changes, loop-shape rewrites, alignment changes, naming tweaks, or different array-flattening choices will break checks. The test also assumes reverse destruction order for partial/full privatization and distinct behavior between bounded sections and full arrays.

Study notes: bounded slices use explicit nested `cir.for` loops over `acc.data_bounds_ty` lower/upper bounds; full arrays are flattened when profitable (`bitcast` to `[25]` or `[125]`) and initialized/destroyed with pointer-walk `cir.do` loops; partial 3D cases like `ThreeArr[B][B]` show mixed behavior where outer dimensions iterate by bounds while innermost fixed arrays use a flat element walk.
