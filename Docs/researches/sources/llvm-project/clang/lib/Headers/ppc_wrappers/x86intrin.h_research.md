# Research: sources/llvm-project/clang/lib/Headers/ppc_wrappers/x86intrin.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/ppc_wrappers/x86intrin.h`
Purpose: top-level PPC compatibility header for `<x86intrin.h>`. It intentionally errors unless `NO_WARN_X86_INTRINSICS` is defined, then includes `<immintrin.h>` only when `__ALTIVEC__` is present. Integration role is the front door for ported x86-intrinsics code on PowerPC, enforcing an explicit opt-in to the portability warnings. Risk/study note: this header is mostly policy and include routing; unsupported non-AltiVec builds effectively get no intrinsic surface.
