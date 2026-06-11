# Research: sources/llvm-project/clang/test/CodeGenCXX/typeid-most-derived.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/typeid-most-derived.cpp`
Purpose: check when Clang can avoid vtable-based dynamic `typeid` lookup because the operand is statically known to be most-derived. `base_by_value`, `final_ref`, and `final_deref` must not materialize `%vtable`; `base_ref`, `base_deref`, `nonfinal_ref`, and `nonfinal_deref` must. Integration role is optimization/correctness around RTTI lowering; risk is over-devirtualizing non-final/reference cases.
