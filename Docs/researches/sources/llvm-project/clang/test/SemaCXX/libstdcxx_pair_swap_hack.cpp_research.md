# Research: sources/llvm-project/clang/test/SemaCXX/libstdcxx_pair_swap_hack.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/libstdcxx_pair_swap_hack.cpp`
- `Purpose / integration`: Validates a compatibility hack for old libstdc++ / MSVC patterns where `swap` exception specifications recursively mention `swap(member, other.member)` before normal lookup would make that usable.
- `Key points`: Synthetic headers model `array`, `pair`, `priority_queue`, `stack`, `queue`, optional nested namespaces, and an MSVC variant; `static_assert(noexcept(...))` checks the workaround, while namespace `sad` proves ordinary user code still diagnoses self-referential `swap`. Risk is exception-spec lookup either becoming too permissive or too strict.
