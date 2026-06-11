# Research: sources/llvm-project/clang/test/SemaCXX/class-layout.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/class-layout.cpp`
Purpose: ABI/layout regression suite for object size, alignment, packing, virtual inheritance, and tail-padding reuse. Important symbols: `SA` macro, numerous namespace-specific layout scenarios, `CLANG_ABI_COMPAT` gates, packed/non-POD cases. Dependencies/config: many triples, many `-fclang-abi-compat` settings, with and without the new constant interpreter. Integration role: freezes layout behavior across target ABIs and historical Clang ABI compatibility modes, especially packed-base handling and tail-padding reuse. Risks/study notes: this is highly ABI-sensitive by design; even intentional layout-policy changes will trip many assertions here.
