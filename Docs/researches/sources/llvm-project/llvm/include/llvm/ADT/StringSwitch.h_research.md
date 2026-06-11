# Research: sources/llvm-project/llvm/include/llvm/ADT/StringSwitch.h

Source group: `group-006155-134b27f98158`
Grouped report: `Docs/researches/groups/group-006155-134b27f98158_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/StringSwitch.h`
- Purpose: fluent switch-like matcher for string literals returning an arbitrary value.
- Important symbols: `Case`, `Cases`, `StartsWith`, `EndsWith`, case-insensitive `...Lower` variants, `Predicate`, `Default`, and `DefaultUnreachable`; result storage is `std::optional<T>`.
- Dependencies/integration: built on `StringRef`/`StringLiteral`, `function_ref`, and `llvm_unreachable`.
- Risks: stores/moves `T` into the first matched branch, so branch ordering matters and `T` move cost/semantics matter; `operator R()` falls through to `DefaultUnreachable`, which is fatal if no case matched.
- Study notes: matching is first-hit wins; the private `CaseImpl`/`CaseLowerImpl` short-circuit once `Result` is set.
