# Research: sources/llvm-project/clang/test/Analysis/Malloc+MismatchedDeallocator+NewDelete.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Malloc+MismatchedDeallocator+NewDelete.cpp`
Cross-checker test covering `unix.Malloc`, `unix.MismatchedDeallocator`, and `cplusplus.NewDelete`. It exercises double free, leak, use-after-free, freeing stack addresses, offset frees, and mismatched `malloc`/`delete` plus escape scenarios through calls/globals. Study note: several cases assert checker precedence, e.g. double-free should win over mismatched-deallocator when both are plausible.
