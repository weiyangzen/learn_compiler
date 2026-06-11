# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_state_funs.c

Source group: `group-005114-6ce2ed13816e`
Grouped report: `Docs/researches/groups/group-005114-6ce2ed13816e_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_state_funs.c`
- Purpose: tests miscellaneous SME state/query/helper ACLE functions and their constant-folding or lowering behavior.
- Important symbols/configuration: includes `<arm_sme.h>`; RUN lines cover C and C++ IR plus assembly; functions use `__arm_streaming`, `__arm_streaming_compatible`, and `__arm_out("za")`.
- Dependencies: FileCheck matches `@llvm.aarch64.sme.in.streaming.mode()`, `@__arm_za_disable()`, `@__arm_sme_state()`, and streaming-compatible libc-style helpers `@__arm_sc_memcpy/memmove/memset/memchr`.
- Integration role: shows three distinct frontend behaviors: `__arm_in_streaming_mode()` folds to a constant in known streaming/non-streaming contexts, `__arm_has_sme()` becomes a state-query call plus sign test on the first returned `i64`, and `svundef_za()` is treated as a ZA state effect with no emitted body code.
- Study notes: `__arm_sc_*` helpers are emitted as ordinary calls rather than LLVM intrinsics; `__arm_sme_state()` returns a two-`i64` aggregate with a special calling convention in the check output.
- Risks: semantic meaning of the returned state bits is opaque here; the test only locks down current lowering strategy, not the full ABI contract.
