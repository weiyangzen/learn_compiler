# Research: sources/llvm-project/clang/test/CodeGenCXX/address-space-ref.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/address-space-ref.cpp`
- Purpose: Checks reference parameter/result attributes for alternate address spaces, especially `dereferenceable` and `nonnull`.
- Key points: complete type alias `a __attribute__((address_space(1)))` in `foo` should get `dereferenceable(4)` on args/result; incomplete AS1 type `b` in `bar` should get neither `dereferenceable` nor `nonnull`; incomplete AS0 type `bc&` in `bar2` is sensitive to `-fno-delete-null-pointer-checks`. Study note: good reference for how completeness and null-pointer assumptions affect emitted IR attributes.
