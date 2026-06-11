# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/aix-destructor-attribute.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/aix-destructor-attribute.c`
Purpose: tests two AIX destructor strategies: plain `llvm.global_dtors` versus wrapper-based `atexit`/`unatexit` registration under `-fregister-global-dtors-with-atexit`; key symbols are `bar/bar2/bar3`, generated `__GLOBAL_init_*` and `__GLOBAL_cleanup_*` helpers, and conditional destructor calls based on `unatexit` return values; integration role is locking AIX-specific global-dtor lowering policy; risk/study note: `bar3(int)` being treated like a destructor is notable because the test is about registration mechanics, not signature validation.
