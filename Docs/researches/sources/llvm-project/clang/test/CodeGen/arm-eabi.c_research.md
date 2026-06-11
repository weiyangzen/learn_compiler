# Research: sources/llvm-project/clang/test/CodeGen/arm-eabi.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-eabi.c`
Purpose: tests whether large struct copies call `__aeabi_memcpy4` or plain `memcpy` depending on triple and `-meabi`. The source operation is a struct assignment through a pointer cast, so the file is really checking libcall selection policy rather than language semantics. Risk is target-runtime mismatch in emitted helper names.
