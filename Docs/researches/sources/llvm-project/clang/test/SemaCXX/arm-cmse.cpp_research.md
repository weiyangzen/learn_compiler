# Research: sources/llvm-project/clang/test/SemaCXX/arm-cmse.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/arm-cmse.cpp`
Purpose: verifies that `cmse_nonsecure_entry` in C++ requires C linkage under `-mcmse`. `foo` is the accepted case via `extern "C"`, while `bar` is rejected. Integration role is Arm CMSE attribute validation at function-type level.
