# Research: sources/llvm-project/clang/test/SemaCXX/builtin-std-move.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/builtin-std-move.cpp`
Purpose: extensive builtin interception coverage for `std::move`, `move_if_noexcept`, `forward`, `forward_like`, `as_const`, and addressof functions. Important symbols: namespace `std` overload set with `static_assert(T::moveable)` tripwires, `A/B/C/D`, `placement_new`, and the bad-signature override at the end. Dependencies/config: C++17/C++20, optional `NO_CONSTEXPR`, optional experimental constant interpreter. Integration role: ensures builtin lowering avoids instantiating the library templates in direct-call contexts, enforces non-addressability, preserves `const` warnings, and diagnoses unsupported signatures. Risks/study notes: mixes constexpr behavior, addressability rules, and library-builtin recognition, so it is fragile by design.
