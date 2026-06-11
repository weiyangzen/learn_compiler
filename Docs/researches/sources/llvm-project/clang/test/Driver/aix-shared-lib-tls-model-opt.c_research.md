# Research: sources/llvm-project/clang/test/Driver/aix-shared-lib-tls-model-opt.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-shared-lib-tls-model-opt.c`
Purpose: validates the AIX-only `-maix-shared-lib-tls-model-opt` option by checking the emitted LLVM IR function attributes include `+aix-shared-lib-tls-model-opt` only on supported 64-bit AIX, and are rejected elsewhere. Integration role: bridges driver option gating to IR-level target feature emission. Study note: this is a good pattern for testing driver flags via emitted IR attributes rather than `-###`.
