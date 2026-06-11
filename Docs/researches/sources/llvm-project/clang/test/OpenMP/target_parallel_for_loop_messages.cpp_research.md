# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_loop_messages.cpp

Source group: `group-005933-4f940ce8a434`
Grouped report: `Docs/researches/groups/group-005933-4f940ce8a434_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_loop_messages.cpp`
- Purpose: canonical-loop and control-flow diagnostics for `target parallel for`, covering integer loops, iterators, collapse, threadprivate iteration vars, range-for rejection in OpenMP 4.5, and forbidden `break`/`return`.
- Important symbols/config: `test_iteration_spaces`, custom iterator types `Iter0`/`Iter1`/`GoodIter`, templates `TC` and `dotest_gt`, threadprivate `sii`, and many checks for canonical init/cond/inc forms, monotonic step direction, iterator-difference availability, and exception/control-flow restrictions inside regions.
- Dependencies: OpenMP 4.5 vs newer condition rules (`!=` allowed in omp5), C++11 iterators/exceptions, and Sema loop canonicalization.
- Integration role: foundational semantic test for the loop form underlying `target parallel for`; many other clause tests assume this canonical-loop machinery works.
- Risks/study notes: one of the broadest semantics files here; it doubles as documentation for Clang’s canonical-loop recognizer and iterator support limits.
