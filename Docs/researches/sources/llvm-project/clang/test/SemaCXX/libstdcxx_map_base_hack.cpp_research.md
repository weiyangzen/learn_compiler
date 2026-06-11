# Research: sources/llvm-project/clang/test/SemaCXX/libstdcxx_map_base_hack.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/libstdcxx_map_base_hack.cpp`
- `Purpose / integration`: Negative test confirming Clang no longer carries a workaround for a broken libstdc++ friend declaration of `_Map_base`.
- `Key points`: The real declaration needs five template parameters; the friend declaration supplies too few and must error during `X1<int>` instantiation. Study note: useful for understanding where library-specific hacks were intentionally removed.
