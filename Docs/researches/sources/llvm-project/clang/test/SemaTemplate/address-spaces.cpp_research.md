# Research: sources/llvm-project/clang/test/SemaTemplate/address-spaces.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/address-spaces.cpp`
This tests preservation of address-space qualifiers through template deduction, partial specialization, overload ordering, and function calls. Core symbols are `int_1`, `int_2`, `remove_pointer`, `is_pointer_in_address_space_1`, `accept_any_pointer`, and `order1`; expected errors show that deduced pointee types retain address-space qualifiers. Integration-wise it is a target-extension Sema test; the main risk is canonicalization dropping address spaces and thereby picking wrong overloads or accepting invalid conversions.
