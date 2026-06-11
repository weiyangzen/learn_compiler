# Research: sources/llvm-project/clang/test/Lexer/has_extension_cxx.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_extension_cxx.cpp`
Purpose: C++ version of `__has_extension` feature probing across standard modes. Important symbols/config: checks availability of many C++11/14/20/23 features, with some expected to appear only in later modes (`cxx_init_captures`, `cxx_generalized_nttp`, `cxx_explicit_this_parameter`). Dependencies/integration: PP builtin tables across evolving standards. Risks/study notes: useful map of Clang’s chosen feature granularity.
