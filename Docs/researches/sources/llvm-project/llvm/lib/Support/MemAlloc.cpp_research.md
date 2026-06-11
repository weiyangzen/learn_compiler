# Research: sources/llvm-project/llvm/lib/Support/MemAlloc.cpp

Source group: `group-006388-9b2de14c11fd`
Grouped report: `Docs/researches/groups/group-006388-9b2de14c11fd_research.md`

## `sources/llvm-project/llvm/lib/Support/MemAlloc.cpp`
- Purpose: ABI-stable wrappers for aligned buffer allocation/deallocation.
- Important symbols: `allocate_buffer`, `deallocate_buffer`.
- Dependencies/integration: wraps global `operator new/delete` with feature-gated aligned/sized forms, keeping those details out of headers.
- Risks/study notes: callers must pass the matching `Size`/`Alignment` back to `deallocate_buffer()`. Allocation failure is fatal via `report_bad_alloc_error`.
