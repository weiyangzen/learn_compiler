# Research: sources/llvm-project/clang/test/CodeGen/AArch64/gcs.c

Source group: `group-005106-2229b1e8f664`
Grouped report: `Docs/researches/groups/group-005106-2229b1e8f664_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/gcs.c`
- Purpose: verifies lowering of Guarded Control Stack ACLE builtins when `+gcs` is enabled.
- Important symbols/configuration: `__chkfeat(_CHKFEAT_GCS)`, `__gcspr()`, `__gcspopm()`, `__gcsss(p)`; run line uses `-target-feature +gcs`.
- Dependencies: includes `<arm_acle.h>`; relies on LLVM intrinsics `llvm.aarch64.chkfeat`, `llvm.read_volatile_register.i64`, `llvm.aarch64.gcspopm`, and `llvm.aarch64.gcsss`.
- Integration role: checks the ACLE-to-LLVM intrinsic mapping for feature probing, GCS stack pointer access, pop, and stack switching helpers.
- Risks: exact IR structure is intentionally checked, including temporary allocas around source arguments; frontend cleanup or intrinsic signature changes will break it.
- Study notes: `test_chkfeat` expects an XOR of the intrinsic result with the original feature mask, so it is testing the ACLE wrapper contract, not just intrinsic emission.
