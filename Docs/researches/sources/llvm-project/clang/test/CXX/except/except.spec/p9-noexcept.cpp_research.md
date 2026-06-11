# Research: sources/llvm-project/clang/test/CXX/except/except.spec/p9-noexcept.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/except/except.spec/p9-noexcept.cpp`
- LLVM IR test for `noexcept` EH lowering. A potentially throwing call inside `target() noexcept` must land in `__clang_call_terminate`, while `target() noexcept(false)` may be emitted as a plain call.
- Important symbols are `target`, `reverse`, and the `NR_NUW` attribute check. Study note: this is the `noexcept` analogue to `p9-dynamic.cpp`, focused on termination lowering rather than type filtering.
