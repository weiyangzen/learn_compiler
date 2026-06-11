# Research: sources/llvm-project/clang/test/Driver/freebsd.cpp

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/freebsd.cpp`
C++-specific FreeBSD toolchain test for stdlib selection and profiling variants. It verifies default/platform `libc++` vs `libstdc++`, `-pg` choosing `-lc++_p`/`-lm_p` on older FreeBSD, and sysrooted libc++ include path injection; ABI relevance comes from library/runtime selection.
