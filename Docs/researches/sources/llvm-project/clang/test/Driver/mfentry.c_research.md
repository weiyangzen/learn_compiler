# Research: sources/llvm-project/clang/test/Driver/mfentry.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mfentry.c`
Purpose: validates `-mfentry` support on s390x and x86, rejection on powerpc64le, and interaction with `-pg`/optimization for frame-pointer policy. Important checks prove that some x86_64 `-pg -mfentry` paths force `-mframe-pointer=all`, while one Linux optimized case allows `none`. Integration role: ties instrumentation mode to frame-pointer requirements. Risk: this is policy-heavy and target-dependent.
