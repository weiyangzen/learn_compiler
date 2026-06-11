# Research: sources/llvm-project/clang/test/SemaCXX/libstdcxx_common_type_hack.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/libstdcxx_common_type_hack.cpp`
- `Purpose / integration`: Tests Clang’s libstdc++ compatibility hack for pre-standard `decltype` assumptions used by early `std::common_type`. It distinguishes system-header behavior from normal user-code semantics.
- `Key points`: The faux header’s `common_type<A,B>::type` uses `decltype(true ? declval<A>() : declval<B>())`; aliasing `T` to that type is accepted under the hack, while a direct user alias `U = decltype(...)` still errors as a different type. Risk area is silently changing trait results for old libstdc++ snapshots.
