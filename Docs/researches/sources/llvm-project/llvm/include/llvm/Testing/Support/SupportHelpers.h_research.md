# Research: sources/llvm-project/llvm/include/llvm/Testing/Support/SupportHelpers.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Testing/Support/SupportHelpers.h`
Purpose: shared testing helpers for printing/matching `Error`/`Expected` and for temp filesystem fixtures. Important symbols: `ErrorHolder`, `ExpectedHolder<T>`, `PrintTo` overloads, `ValueIs`, and RAII utilities `TempDir`, `TempLink`, `TempFile`. Dependencies: LLVM filesystem/path/raw stream support plus gMock/gTest printers. Integration role: lets LLVM unit tests assert on `std::optional`, error objects, and temporary files/dirs without bespoke boilerplate. Risks/study notes: RAII destructors call `EXPECT_FALSE`, so failures are reported as test assertions rather than hard cleanup handling; temp objects clear their stored path on creation/write failure to avoid double-cleanup.
