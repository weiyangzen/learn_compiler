# Research: sources/llvm-project/clang/test/SemaTemplate/address_space-dependent.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/address_space-dependent.cpp`
Broad negative suite for dependent address-space attributes. It covers duplicate address-space qualifiers, forbidden automatic variables/fields/function types with address spaces, substitution failure in parameter declarations, negative and oversized address spaces, ambiguous overloads from distinct dependent qualifiers, and partial specialization deduction via `partial_spec_deduce_as`. Integration role is attribute Sema in dependent contexts; study note: many diagnostics are intentionally deferred until instantiation from `main()`.
