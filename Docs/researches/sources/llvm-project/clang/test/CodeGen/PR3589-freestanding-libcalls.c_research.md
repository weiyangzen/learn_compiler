# Research: sources/llvm-project/clang/test/CodeGen/PR3589-freestanding-libcalls.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PR3589-freestanding-libcalls.c`
Purpose: regression for libcalls under `-ffreestanding`; `f0()` calls `printf("hello\n")`, and the RUN lines assert normal O2 may introduce a `puts` declaration while freestanding mode must not; integration role is locking the frontend/libcall-optimizer contract about hosted assumptions; risk/study note: the check is grep-based and only observes declaration presence, not full callsite transformation details.
