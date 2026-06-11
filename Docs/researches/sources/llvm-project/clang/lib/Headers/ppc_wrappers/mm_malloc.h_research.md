# Research: sources/llvm-project/clang/lib/Headers/ppc_wrappers/mm_malloc.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/ppc_wrappers/mm_malloc.h`
Purpose: PowerPC implementation of `_mm_malloc`/`_mm_free` for code ported from x86 intrinsic ecosystems. Key logic is `_mm_malloc(size, alignment)` using `posix_memalign`, with a floor on alignment equal to `sizeof(__vector float)` to satisfy PowerPC64 ELFv2 vector ABI alignment, plus `_mm_free` forwarding to `free`. Dependencies are `<stdlib.h>` and an explicit `posix_memalign` declaration. Risk/study note: allocation semantics intentionally differ from raw requested alignment when the caller asks for something smaller than vector alignment.
