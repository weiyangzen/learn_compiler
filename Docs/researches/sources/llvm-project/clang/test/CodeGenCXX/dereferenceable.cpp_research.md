# Research: sources/llvm-project/clang/test/CodeGenCXX/dereferenceable.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dereferenceable.cpp`
Purpose: checks `dereferenceable`/`nonnull` parameter and return attributes for references to non-virtual vs virtual-derived classes. Important symbols are `A`, `B`, `C`, and overloaded `f(B&)` / `f(C&)`; checks expect `dereferenceable(24)` for `B` and only `dereferenceable(8)` for `C` due to virtual-base uncertainty. Study note: this is an optimization-contract test tied to object layout knowledge.
