# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-no-libc-functions-in-c.c

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-no-libc-functions-in-c.c`
Tiny language-boundary regression: in C/ObjC mode, `__asan_memcpy` should not be treated as a libc unsafe-call diagnostic source, but raw `p[5]` still warns. It prevents C++-specific libc-name logic from leaking into C.
