# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-outline-ops.cpp

Source group: `group-005080-61023431bc6f`
Grouped report: `Docs/researches/groups/group-005080-61023431bc6f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-outline-ops.cpp`

Purpose: Clang CIR regression test for OpenACC `reduction` codegen on a nontrivial C++ record type with overloaded operators. It checks that `#pragma acc parallel reduction(...)` produces the expected `acc.reduction.recipe` IR for scalar objects, fixed-size arrays, and bounded array sections.

Important symbols/configuration:
- `// RUN:` invokes `clang_cc1` with `-fopenacc -emit-cir -fclangir` and pipes output to `FileCheck`.
- `HasOperatorsOutline` is the reduction element type. It has mixed fields (`int`, `unsigned`, `float`, `double`, `bool`), a destructor, and copy assignment, which forces the generated recipe to handle construction/destruction and assignment explicitly.
- Free operators define the reduction semantics Clang should lower to:
  - `operator+=`, `operator*=`, `operator&=`, `operator|=`, `operator^=`
  - `operator&&`, `operator||`
  - `operator<` for `min`/`max`
- `acc_compute<T>()` is the single template test body. It declares `someVar` and `someVarArr[5]`, then emits many OpenACC reductions over:
  - scalar `someVar`
  - whole array `someVarArr`
  - indexed/bounded array reductions like `someVarArr[2]`
- `uses()` instantiates `acc_compute<HasOperatorsOutline>()`, ensuring the template is emitted.

Dependencies/integration role:
- Depends on Clang OpenACC parsing/semantic lowering and CIR emission for `acc.reduction.recipe`, `cir.alloca`, `cir.get_member`, `cir.ptr_stride`, `cir.for`, `cir.do`, `cir.ternary`, and `acc.data_bounds_ty`.
- Integrates C++ operator resolution with OpenACC reduction lowering: the combiner must call the correct mangled operator/assignment/destructor symbols.
- Serves as ABI-sensitive coverage for record layout access and mangled-name selection in CIR.

What the checks validate:
- Scalar reductions initialize each field to the operator identity:
  - `+`, `|`, `^`, `||` => zero/false
  - `*`, `&&` => one/true
  - `&` => all-ones / bit-pattern true
  - `max` => type minima
  - `min` => type maxima
- Scalar combiners either call the compound operator directly or, for `min`/`max` and logical ops, call `operator<`/`operator&&`/`operator||` then copy-assign into the LHS.
- Destroy blocks call `HasOperatorsOutline::~HasOperatorsOutline()` for temporary reduction storage.
- Array reductions generate element-wise init/combine/destroy loops using pointer decay plus `cir.ptr_stride`.
- Bounded array-section reductions thread an `acc.data_bounds_ty` argument through init/combine/destroy and iterate only within lower/upper bounds.

Risks:
- Extremely brittle test: it hard-codes field positions, constant spellings, loop shapes, and mangled names, so harmless CIR formatting or ABI changes can break it.
- The struct field indices in checks are layout-sensitive; any change to CIR record-member numbering or padding representation would invalidate many assertions.
- Logical reductions (`&&`, `||`) are checked as eager operator calls plus assignment, so changes in lowering strategy may require widespread test updates.

Study notes:
- This file is useful for understanding how CIR models OpenACC reductions as recipes with three phases: `init`, `combiner`, `destroy`.
- It also shows the distinction between whole-array lowering and bounded-section lowering: whole arrays often use fixed trip counts, while sectioned reductions use `acc.get_lowerbound`/`acc.get_upperbound`.
- The final un-checked `someVarArr[1:1]` pragmas appear to ensure those syntactic forms compile, without pinning their exact CIR.
