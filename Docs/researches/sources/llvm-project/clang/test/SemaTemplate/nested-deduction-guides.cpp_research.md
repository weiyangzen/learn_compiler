# Research: sources/llvm-project/clang/test/SemaTemplate/nested-deduction-guides.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/nested-deduction-guides.cpp`
Covers explicit deduction guides for nested class templates and a complex namespace (`GH94614`) ensuring dependent aliases in outer/inner scopes participate correctly. `A<void>::B b = 123` validates nested guide `template<typename U> B(U) -> B<U>`, while `Outer<char,int>::Inner` constructors test dependent alias names like `Trouble`, `Trouble2`, and `Paranoid::Trouble5`. Integration role is CTAD for nested templates and scope hygiene; notable risk is accidental injection of alias declarations into the TU, explicitly tested.
