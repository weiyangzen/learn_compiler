# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/loop-reduction-clause-outline-ops.cpp

Source group: `group-005086-0db7f6c86603`
Grouped report: `Docs/researches/groups/group-005086-0db7f6c86603_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/loop-reduction-clause-outline-ops.cpp`
- Purpose: regression test for CIR OpenACC `reduction` lowering when the reduced type is a non-trivial C++ record with overloaded operators, including scalar objects, fixed-size arrays, and bounded array sections.
- Key symbols: `HasOperatorsOutline` has mixed scalar fields plus a destructor and copy assignment; free operators `+=`, `*=`, `&=`, `|=`, `^=`, `&&`, `||`, and `<` are the semantic hooks the combiner logic must call. `acc_loop<T>()` emits all pragma variants; `uses()` forces instantiation with `HasOperatorsOutline`.
- What is verified: `acc.reduction.recipe` emission for `add`, `mul`, `max`, `min`, `iand`, `ior`, `xor`, `land`, `lor`. The `init` region must materialize operator-specific identity values per field, the `combiner` must call the correct mangled operator or comparison/assignment sequence, and the `destroy` region must run `HasOperatorsOutline::~HasOperatorsOutline()` on temporaries.
- Array coverage: whole-array reductions check elementwise init/combine/destroy over `T[5]`; slice reductions like `someVarArr[2]` check bounded recipes with `!acc.data_bounds_ty`, lower/upper bound extraction, looped initialization, elementwise combination, and reverse-order destruction.
- Integration role: this is a CIR/MLIR contract test for Clang’s OpenACC lowering path, especially the bridge from C++ operator semantics to generated `acc.reduction.recipe` regions and array-section bookkeeping.
- Dependencies visible here: `-fopenacc`, `-emit-cir`, `-fclangir`, `FileCheck`, CIR ops such as `cir.get_member`, `cir.ptr_stride`, `cir.for`, `cir.do`, `cir.ternary`, and ACC ops like `acc.reduction.recipe`, `acc.get_lowerbound`, `acc.get_upperbound`.
- Risks: very brittle to CIR struct layout/member numbering, mangled names, exact floating-point identity constants, and whether the compiler chooses unrolled versus loop-based initialization. The checks also encode destruction order, so ABI or lowering changes can break this test even if semantics stay valid.
- Study notes: compare scalar vs whole-array vs bounded-section recipes; note that `max`/`min` are not operator-overload reducers directly, but synthesize compare-select-assign using `operator<` and copy assignment.
