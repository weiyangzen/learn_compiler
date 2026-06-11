# Research: sources/llvm-project/clang/test/SemaCXX/cxx98-compat-pedantic.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx98-compat-pedantic.cpp`
- Purpose: pedantic compatibility coverage for many post-C++98 features accepted by later standards or GNU modes.
- Important symbols: `#line` overflow, variadic macros, trailing enum commas, pointer/function casts, `extern template`, `long long`, binary literals, and temporary-binding copy-ctor warnings.
- Dependencies/configuration: multiple runs across C++98/C++11/C++1y and pedantic/non-pedantic warning modes.
- Integration role: confirms compatibility warnings fire even when the feature is otherwise accepted, and that severity differs with mode.
- Risks/study notes: useful as a warning-policy map; less about semantics than about standard-version compatibility surfaces.
