# Research: sources/llvm-project/clang/test/SemaCXX/short-wchar-sign.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/short-wchar-sign.cpp`
Positive configuration test asserting that `wchar_t` sign differs between short-unsigned configurations and regular 4-byte Darwin behavior. The single array bound uses `(wchar_t(-1) < wchar_t(0)) == (sizeof(wchar_t) == 4)` to encode the property. Integration role is target/configuration semantics for fundamental type signedness.
