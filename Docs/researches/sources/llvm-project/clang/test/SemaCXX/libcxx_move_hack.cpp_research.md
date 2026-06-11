# Research: sources/llvm-project/clang/test/SemaCXX/libcxx_move_hack.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/libcxx_move_hack.cpp`
- `Purpose / integration`: Legacy compatibility test for libc++ 3.1’s C++98 fake-rvalue-reference emulation in `std::move` / `std::forward`. It ensures Clang accepts the type-trait-based overload pattern.
- `Key points`: Fake `std::rv`, `enable_if`, and `__is_convertible` drive by-value vs by-reference return selection; assignments in `f` validate that both ordinary types and fake-rvalue types pass semantic checks. This is a library-interop regression test, not a standard-conformance feature.
