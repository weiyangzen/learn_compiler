# Research: sources/llvm-project/llvm/include/llvm/Support/MemAlloc.h

Source group: `group-006235-11ef6d4f2a81`
Grouped report: `Docs/researches/groups/group-006235-11ef6d4f2a81_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/MemAlloc.h`
Purpose: allocation helpers that abort on failure instead of returning null, plus aligned buffer allocation APIs. Important symbols: inline `safe_malloc`, `safe_calloc`, `safe_realloc`; declared `allocate_buffer` and `deallocate_buffer`. Dependencies: `Compiler.h`, `ErrorHandling.h`, `<cstdlib>`. Integration role: centralizes LLVM’s fail-fast allocation policy and exposes aligned allocation primitives that map onto platform/compiler support. Risks/study notes: zero-sized allocations intentionally retry with size 1 because C allocation-on-zero is implementation-defined; these APIs are not exception-style recovery points, they terminate via `report_bad_alloc_error`.
