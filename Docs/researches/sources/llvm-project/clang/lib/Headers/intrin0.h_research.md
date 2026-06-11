# Research: sources/llvm-project/clang/lib/Headers/intrin0.h

Source group: `group-004936-0e50148c3614`
Grouped report: `Docs/researches/groups/group-004936-0e50148c3614_research.md`

## `sources/llvm-project/clang/lib/Headers/intrin0.h`
Purpose: lower-level companion to `intrin.h` that declares baseline MSVC-style intrinsics, especially atomic/interlocked families and bit-scan utilities across x86 and ARM targets.

- Important symbols/config: guarded by `_MSC_VER`; otherwise `#include_next <intrin0.h>`. Conditional declarations depend heavily on `__x86_64__`, `__i386__`, `__arm__`, `__aarch64__`, and `__arm64ec__`.
- Dependencies: optionally includes `adcintrin.h` on x86_64 non-`arm64ec`; otherwise mostly declaration-only and expects compiler/runtime support elsewhere.
- Integration role: shared declaration substrate for Windows intrinsic support before the richer architecture-specific headers are layered in by `intrin.h`.
- Risks: almost everything here is declaration-only, so correctness depends on matching compiler builtin lowering and Windows ABI expectations. The ARM/AArch64 interlocked API surface is large and encoded via suffixes like `_acq`, `_rel`, `_nf`; misuse would affect memory-order semantics.
- Study notes: useful for understanding the breadth of MSVC compatibility surface and how Clang splits pure declarations from inline definitions.
