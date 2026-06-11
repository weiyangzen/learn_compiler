# Research: sources/llvm-project/clang/include/clang/Tooling/Inclusions/HeaderIncludes.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Inclusions/HeaderIncludes.h`
- Main include-editing utility: computes insertion/removal replacements for `#include`/`#import` directives while respecting style/category rules.
- `IncludeCategoryManager` assigns include priorities and recognizes main headers; `HeaderIncludes` parses existing directives, tracks category blocks and insertion bounds, and exposes `insert`/`remove`.
- Integration/risk: insertion deliberately avoids code regions outside leading include blocks and may need to add a C++20 global module fragment declaration. Category bookkeeping and “exact spelling” duplicate checks are the main study points.
