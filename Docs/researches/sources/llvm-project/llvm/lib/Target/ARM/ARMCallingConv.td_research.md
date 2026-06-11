# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMCallingConv.td

Source group: `group-006473-e853bb9e66f0`
Grouped report: `Docs/researches/groups/group-006473-e853bb9e66f0_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMCallingConv.td`
- Purpose: TableGen specification of ARM calling conventions and callee-saved register lists.
- Important symbols/config: defines `CC_ARM_APCS`, `RetCC_ARM_APCS`, `FastCC_ARM_APCS`, `CC_ARM_APCS_GHC`, `CC_ARM_AAPCS_Common`, `RetCC_ARM_AAPCS_Common`, `CC_ARM_AAPCS`, `RetCC_ARM_AAPCS`, `CC_ARM_AAPCS_VFP`, `RetCC_ARM_AAPCS_VFP`, and `CC_ARM_Win32_CFGuard_Check`. It also defines many CSR sets such as `CSR_AAPCS`, `CSR_iOS`, `CSR_FIQ`, split-push variants, SwiftError/SwiftTail variants, and interrupt-specific FP/NEON save lists.
- Dependencies/config: uses TableGen CC combinators (`CCIfType`, `CCAssignToReg`, `CCAssignToStackWithShadow`, `CCCustom`, `CCDelegateTo`, `CCIfConsecutiveRegs`, etc.) plus ARM register names. Custom hooks named here are implemented in `ARMCallingConv.cpp`.
- Integration role: this file is the ABI policy source that generates large parts of ARM argument/return assignment and preserved-register masks consumed by register info, call lowering, and general call ABI code.
- Risks/study notes: many ABI subtleties are encoded declaratively here: aligned `i64/f64` pairs, Swift special registers, HFA/HVA handling, byval rules, iOS deviations, and interrupt save sets. Because register-save list order affects frame index slot allocation, the comments about push order are operationally significant, not just documentation.
