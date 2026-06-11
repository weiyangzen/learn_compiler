# Research: sources/llvm-project/clang/test/SemaCXX/attr-musttail.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-musttail.cpp`
Purpose: negative/positive semantic coverage for `[[clang::musttail]]` on C++ `return` statements under `-fms-extensions -fcxx-exceptions -fopenmp` for `x86_64-linux`. Important symbols are the many small functions exercising signature matching, member/non-member calls, lambdas, destructors, temporaries, VLAs, try blocks, and pointer-to-member cases; integration role is front-end enforcement of tail-call ABI constraints, with major risks around trivial-destructor/lifetime rules and special member functions.
