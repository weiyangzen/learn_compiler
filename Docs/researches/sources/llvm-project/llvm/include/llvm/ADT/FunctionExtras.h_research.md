# Research: sources/llvm-project/llvm/include/llvm/ADT/FunctionExtras.h

Source group: `group-006151-a201c39401f3`
Grouped report: `Docs/researches/groups/group-006151-a201c39401f3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/FunctionExtras.h`
Purpose: `unique_function` is LLVM’s move-only callable type erasure, analogous to `std::function` but supporting move-only targets and const-qualified call operators. Important internals are `detail::UniqueFunctionBase`, inline-vs-heap storage (`3 * sizeof(void*)` inline buffer), `PointerUnion`/`PointerIntPair` callback tagging, trivial/non-trivial callback tables, and the two public specializations `unique_function<R(P...)>` and `unique_function<R(P...) const>`; it depends on LLVM pointer utility types and allocation helpers. Risks/study notes: there is no copy support or allocator customization, parameter passing is ABI-tuned through `AdjustedParamT`, exception-safety guarantees are intentionally weak in move assignment, and const qualification controls which callable overload set is admissible.
