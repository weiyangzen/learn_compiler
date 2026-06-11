# Research: sources/llvm-project/clang/test/OpenMP/dispatch_ast_print.cpp

Source group: `group-005849-5a45dd39f50f`
Grouped report: `Docs/researches/groups/group-005849-5a45dd39f50f_research.md`

## `sources/llvm-project/clang/test/OpenMP/dispatch_ast_print.cpp`
Purpose: AST print/dump regression test for OpenMP `dispatch` and `declare variant`, including PCH round-tripping. It ensures both pretty-printing and AST structure preserve dispatch clauses and variant associations.

Important symbols/configuration: `foo_gpu` is the variant for `foo` via `#pragma omp declare variant(... ) match(construct={dispatch}, device={arch(arm)})`. Template `fooTemp<T, TP>()` tests templated dispatch with `nowait`. `test_one()` exercises `depend(in:var)`, `nowait`, `novariants(...)`, `nocontext(...)`, `device(dev)`, and `is_device_ptr(dp)`. `Obj`, `A`, and `Obj2` extend coverage to instance methods, static methods, overloaded assignment operators, braced-init assignment, and explicit `operator=` calls.

Dependencies/integration role: This sits on the AST serialization/printing side of Clang OpenMP support. It validates `OMPDispatchDirective`, associated clause nodes, implicit captured expressions for `novariants`/`nocontext`, and `OMPDeclareVariantAttr` attachment for free functions and methods.

Risks: AST-print tests are sensitive to formatting normalization such as qualified-name printing (`this->S::a`, `Obj::disp_method2`) and clause ordering. The operator-assignment cases likely depend on subtle C++ AST shapes, so changes in semantic desugaring or pretty-printer behavior can cause churn.

Study notes: This file shows the intended surface syntax for dispatch around a single direct call or assignment expression, and that dispatch-aware variant selection is meant to work for free functions, member functions, statics, and overloaded operators. The PCH runs also indicate these AST nodes/attrs must serialize cleanly.
