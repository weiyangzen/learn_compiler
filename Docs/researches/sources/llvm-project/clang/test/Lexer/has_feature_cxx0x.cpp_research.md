# Research: sources/llvm-project/clang/test/Lexer/has_feature_cxx0x.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_cxx0x.cpp`
Purpose: broad `__has_feature` matrix for C++11 and C++14/17 features across standards and targets. Important symbols/config: probes atomics, lambdas, nullptr, decltype, auto, trailing return, attributes, deleted/defaulted functions, rvalue refs, templates, thread-local, binary literals, init captures, generic lambdas, etc. Dependencies/integration: similar role to `cxx-features.cpp` but uses `__has_feature` rather than SD-6 macros, and includes target-specific TLS expectations. Risks/study notes: helpful for distinguishing Clang internal feature flags from standard feature-test macros.
