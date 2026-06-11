# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_adrd.c

Source group: `group-005123-5a57d913b326`
Grouped report: `Docs/researches/groups/group-005123-5a57d913b326_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_adrd.c`
Purpose: Verifies `svadrd_*` intrinsics lower to `@llvm.aarch64.sve.adrd.*`, i.e. address generation using doubleword-style index scaling.  
Important symbols/config: same `SVE_ACLE_FUNC` dispatch pattern; tests `u32/u64` bases with signed and unsigned `index` operands; `CHECK` and `CPP-CHECK` assert both IR call shape and C++ symbol mangling.  
Dependencies/integration: relies on `<arm_sve.h>` declarations and Clang’s SVE builtin table; `REQUIRES: aarch64-registered-target` ensures backend availability.  
Risks/study notes: only vector index variants are present; if backend naming or builtin signature rules change, this file will fail even if end behavior stays equivalent.
