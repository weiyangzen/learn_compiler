# Research: sources/llvm-project/clang/test/Driver/solaris-ld-values.cpp

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/solaris-ld-values.cpp`
Purpose: same `values-*.o` coverage as the C variant, but for C++ and GNU C++ dialects. Important cases are `-std=c++98/c++11/gnu++98` plus a quirky `-ANSI` x86 check, ensuring the driver picks the expected `Xa`/`Xc` and XPG level objects. Risk: relies on Solaris startup-file conventions that are unusual outside this target family.
