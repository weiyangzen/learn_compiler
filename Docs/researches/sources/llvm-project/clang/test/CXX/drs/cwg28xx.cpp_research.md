# Research: sources/llvm-project/clang/test/CXX/drs/cwg28xx.cpp

Source group: `group-005094-4df97a408e6c`
Grouped report: `Docs/researches/groups/group-005094-4df97a408e6c_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg28xx.cpp`
Purpose: grouped 2800-series DR coverage including recent and future rules. Important symbols/config: consteval destructor ban (`cwg2807`), unevaluated literal warning (`cwg2810`), `decltype(main)` restrictions (`cwg2811`), explicit-object by-value call on noncopyable type (`cwg2813`), `void*` casts in constexpr before C++26 (`cwg2819`), null/past-end dereference in constexpr (`cwg2823`), explicit specialization with trailing `requires` (`cwg2847`), ADL with incomplete associated classes (`cwg2857`), friend pack-index syntax (`cwg2858`), `using enum` alias forms (`cwg2877`), deleted `operator void()` warning (`cwg2882`), odr-use in lambda template defaults (`cwg2883`), constrained default constructors and triviality (`cwg2885`), and noexcept on defaulted ctor/dtor (`cwg2886`). Dependencies/integration: parser, concepts, constexpr, and diagnostics across C++20-C++26 transitions. Risks/study notes: several comments explicitly say “not a DR” or “FIXME”, so this file mixes current implementation choices with unsettled standard direction.
