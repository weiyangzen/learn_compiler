# Research: sources/llvm-project/clang/test/SemaTemplate/member-template-access-expr.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/member-template-access-expr.cpp`
Exercises use of the `template` keyword in member access expressions, explicit destructor calls on dependent types, overload sets mixing template and non-template members, and dependent base qualification. Symbols include `t.template get<U>()`, `t.U::template get<int&>()`, `a_.~A<T>()`, `X1::f1/f2`, `X4::f` with `sizeof(X3<U>().U::m)`, and `this->f<T*>()`. Integration role is parser/Sema coordination for dependent member-template syntax; risk is recovery and pretty-printing of `template` tokens.
