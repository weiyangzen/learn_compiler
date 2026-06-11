# Research: sources/llvm-project/clang/test/Index/index-template-specialization.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-template-specialization.cpp`
Template-specialization indexing with implicit instantiation enabled. `g` constructs `Foo<int>` and calls `foo.f(0)`, while `D<T> : B<T>` exercises template base references; the inline `FIXME` notes that references currently point to template declarations rather than specialization decls. Integration role is specialization/reference policy coverage under `CINDEXTEST_INDEXIMPLICITTEMPLATEINSTANTIATIONS=1`.
