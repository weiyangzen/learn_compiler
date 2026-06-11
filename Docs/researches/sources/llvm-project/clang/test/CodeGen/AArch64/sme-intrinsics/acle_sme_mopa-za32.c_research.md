# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_mopa-za32.c

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_mopa-za32.c`
- Purpose: tests SME multiply-outer-product accumulate intrinsics targeting 32-bit ZA tiles.
- Important symbols/config: covers signed/unsigned integer wide forms (`smopa`, `umopa`, `sumopa`, `usmopa`) plus BF16/F16/F32 floating forms; functions are streaming and `__arm_inout("za")`.
- Dependencies/integration: `<arm_sme.h>` ACLE names map to LLVM intrinsics such as `llvm.aarch64.sme.smopa.wide.nxv16i8`, `mopa.wide.nxv8f16`, and `mopa.nxv4f32`; predicates are narrowed to lane width where needed.
- Risks/study notes: the main study point is mnemonic-to-intrinsic mapping and when the backend uses “wide” variants versus same-width FP forms.
