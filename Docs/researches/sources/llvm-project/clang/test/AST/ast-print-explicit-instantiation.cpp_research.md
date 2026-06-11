# Research: sources/llvm-project/clang/test/AST/ast-print-explicit-instantiation.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-explicit-instantiation.cpp`
Purpose: verifies AST-print of explicit instantiation declarations/definitions for class, function, variable, nested, member, and defaulted template cases. Important symbols span `ns::S`, `ns::foo`, `ns::var`, `X<T>::Inner`, `Outer<T>` members/templates/statics, `A<T>::B<U>::g<V>`, namespace `GH197797`, and defaulted templates `Defaulted`/`defaulted_var`. Integration role: good reference for how Clang prints explicit instantiation syntax in many contexts; risk is medium because many name-qualification rules are covered.
