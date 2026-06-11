# Research: sources/llvm-project/clang/test/Headers/x86-intrinsics-headers.c

Source group: `group-005827-680b3f1c2f4b`
Grouped report: `Docs/researches/groups/group-005827-680b3f1c2f4b_research.md`

## `sources/llvm-project/clang/test/Headers/x86-intrinsics-headers.c`
Purpose: C/C++ include smoke test for Intel intrinsic umbrella headers. Important symbols/config: conditionally includes `<nmmintrin.h>` when `__SSE4_2__` is set and always includes `<immintrin.h>` on x86; runs as C, C with strict vector conversions, and C++. Integration role: verifies umbrella inclusion topology and freestanding compatibility. Risk/study note: explicitly XFAILs Arm64EC because that compatibility layer lacks these intrinsics.
