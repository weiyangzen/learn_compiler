# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMCallingConv.h

Source group: `group-006473-e853bb9e66f0`
Grouped report: `Docs/researches/groups/group-006473-e853bb9e66f0_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMCallingConv.h`
- Purpose: public declarations for ARM calling-convention assignment entry points used by generated and hand-written lowering code.
- Important symbols: declarations for `CC_ARM_AAPCS`, `CC_ARM_AAPCS_VFP`, `CC_ARM_APCS`, `CC_ARM_APCS_GHC`, `FastCC_ARM_APCS`, the Windows CFG checker CC, and matching return CC analyzers.
- Dependencies/config: depends only on generic `CallingConvLower.h`.
- Integration role: this header is the linkage point between callers and the generated/custom CC implementations spread across `.td` and `.cpp`.
- Risks/study notes: the file is purely declarative; the main study value is mapping these names back to the `.td` definitions and `.cpp` custom helpers.
