# Research: sources/llvm-project/clang/lib/Headers/ppc_wrappers/immintrin.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/ppc_wrappers/immintrin.h`
Purpose: umbrella PowerPC header that reconstructs Intel intrinsic include layering on top of PPC wrappers. It simply includes `x86gprintrin.h`, `mmintrin.h`, `xmmintrin.h`, `emmintrin.h`, `pmmintrin.h`, `tmmintrin.h`, and `smmintrin.h`. Integration role is structural: code including `<immintrin.h>` on supported PPC targets gets the wrapper stack with familiar header names. Study note: there is no logic here beyond composition, so behavior lives entirely in the included wrappers.
