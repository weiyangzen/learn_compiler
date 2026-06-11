# Research: sources/llvm-project/clang/test/Modules/Inputs/PR27401/a.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR27401/a.h`
Guarded trait fixtures `integral_constant`, `is_nothrow_default_constructible`, `is_nothrow_move_constructible`, plus `allocator`. Role is lightweight libc++-like base for vector/noexcept tests. Risk/study: builtin `__is_constructible` use is intentional.
