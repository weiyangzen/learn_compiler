# Research: sources/llvm-project/clang/test/SemaCXX/lambda-implicit-this-capture.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/lambda-implicit-this-capture.cpp`
Purpose: warns that implicit capture of `this` via `[=]` is deprecated in C++20 while remaining accepted. Symbols/config: `struct A::f()` with `[=] { return i; }`. Dependencies/integration: warning-mode regression with separate verify prefixes for warning-suppressed runs. Risks/study: this is specifically a standards-evolution warning, not a hard semantic rejection.
