# Research: sources/llvm-project/clang/test/SemaCXX/cxx2c-binding-pack-nontemplate.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2c-binding-pack-nontemplate.cpp`
- Purpose: verifies structured binding packs are rejected outside templates and diagnosed as C++2c-only when appropriate.
- Important symbols: `auto [x, ...rest, y] = arr;` and `constexpr auto [x_c, ...rest_c, y_c] = arr;`.
- Dependencies/configuration: runs in `-std=c++26`, `-std=c++2c`, and `-std=c++23` with compat/extension warnings.
- Integration role: language-version and context gating for binding packs.
- Risks/study notes: this file isolates the “pack declaration outside template” rule from the richer success cases in the main binding-pack test.
