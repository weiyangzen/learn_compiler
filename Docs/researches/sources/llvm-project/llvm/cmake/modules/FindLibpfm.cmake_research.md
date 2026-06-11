# Research: sources/llvm-project/llvm/cmake/modules/FindLibpfm.cmake

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/FindLibpfm.cmake`
- Purpose: optional discovery/probing for `libpfm4` and one feature bit in its headers.
- Important symbols/configuration: gated by `LLVM_ENABLE_LIBPFM`; result vars `HAVE_LIBPFM`, `LIBPFM_HAS_FIELD_CYCLES`, plus intermediate header/library probe vars.
- Dependencies/integration: uses `CheckLibraryExists`, `CheckIncludeFile`, `CheckCXXSourceCompiles`; only enables support if the library and three perfmon headers are all present.
- Risks/study notes: the bitfield member probe for `perf_branch_entry.cycles` is a compile test because `CheckStructHasMember` cannot handle bitfields. Consumers should treat `HAVE_LIBPFM` and `LIBPFM_HAS_FIELD_CYCLES` as separate capability gates.
