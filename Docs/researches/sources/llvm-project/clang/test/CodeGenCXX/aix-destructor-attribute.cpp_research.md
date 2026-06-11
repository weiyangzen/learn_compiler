# Research: sources/llvm-project/clang/test/CodeGenCXX/aix-destructor-attribute.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aix-destructor-attribute.cpp`
- Purpose: AIX/XCOFF regression for `__attribute__((destructor))`, comparing direct `llvm.global_dtors` registration with the `-fregister-global-dtors-with-atexit` mode.
- Key points: without registration, `bar`, `bar2`, `bar3`, and `_GLOBAL__D_a` appear directly in `@llvm.global_dtors`; with registration, Clang synthesizes `__GLOBAL_init_*` wrappers calling `atexit` and `__GLOBAL_cleanup_*` wrappers using `unatexit` plus fallback destructor calls. Risks/study notes: the generated cleanup control flow is the behavior under test; note that even odd signatures like `bar3(int)` are still exercised for registration mechanics.
