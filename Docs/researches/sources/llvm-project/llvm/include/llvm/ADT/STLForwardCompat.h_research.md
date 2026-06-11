# Research: sources/llvm-project/llvm/include/llvm/ADT/STLForwardCompat.h

Source group: `group-006154-8c6923bab579`
Grouped report: `Docs/researches/groups/group-006154-8c6923bab579_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/STLForwardCompat.h`
Purpose: backports selected C++20/C++23/C++26 library facilities so LLVM can use modern interfaces before bumping its language baseline. Important symbols are `numbers::*`, `remove_cvref(_t)`, `type_identity(_t)`, detection idiom support via `is_detected`, `identity`, `to_address`, constexpr `invoke`, `is_sorted_constexpr`, `transformOptional`, `to_underlying`, `from_range_t`, and the runtime/compile-time `bind_front`/`bind_back` implementations.

Dependencies and integration: it depends only on standard headers plus `Compiler.h`, and many higher-level ADT headers consume these aliases and utilities directly. Risks/study notes: these are compatibility shims intended to disappear as LLVM upgrades standards, so callers should avoid over-coupling to LLVM-only names where a standard spelling is coming; the bind helpers store bound arguments by value, and compile-time callable overloads assert against null function/member pointers.
