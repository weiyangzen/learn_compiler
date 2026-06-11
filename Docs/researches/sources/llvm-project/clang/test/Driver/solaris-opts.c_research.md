# Research: sources/llvm-project/clang/test/Driver/solaris-opts.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/solaris-opts.c`
Purpose: ensures Solaris does not inject `-fno-use-cxa-atexit` by default. This is a small negative regression test around default C++ ABI behavior in the driver. Risk: minimal, but negative checks are useful when defaults are refactored.
