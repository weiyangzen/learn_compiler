# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/InnerPointerChecker.cpp

Source group: `group-004992-c806623f046e`
Grouped report: `Docs/researches/groups/group-004992-c806623f046e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/InnerPointerChecker.cpp`
- Purpose and role: tracks raw pointers into a container’s inner buffer, currently focused on `std::basic_string`, and marks them released when the container mutates or dies so allocator/lifetime checkers can catch use-after-free.
- Important symbols and dependencies: program-state `RawPtrMap` from container region to tracked pointer symbols; `InvalidatingMemberFunctions`, `InnerPointerAccessFunctions`, and `AddressofFunctions`; integration with `allocation_state::markReleased` and exported bug-report visitor helpers in `allocation_state`.
- Risks and study notes: modeling scope is narrow and string-centric (`c_str`, `data`, common mutators, destructor, non-const std ref args); invalidation through any non-const std reference is intentionally conservative; cleanup has to account for dead regions and `LazyCompoundVal`-backed temporaries.
