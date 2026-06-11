# Research: sources/llvm-project/llvm/include/llvm/IR/AutoUpgrade.h

Source group: `group-006197-d14106ea24d3`
Grouped report: `Docs/researches/groups/group-006197-d14106ea24d3_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/AutoUpgrade.h`
- Purpose: declarations for IR/bitcode compatibility upgrade routines used when reading or normalizing older IR constructs.
- Important symbols: `UpgradeIntrinsicFunction`, `UpgradeIntrinsicCall`, `UpgradeInlineAsmString`, `UpgradeCallsToIntrinsic`, `UpgradeGlobalVariable`, `UpgradeModuleFlags`, `UpgradeNVVMAnnotations`, `UpgradeARCRuntime`, `UpgradeSectionAttributes`, `UpgradeFunctionAttributes`, `UpgradeTBAANode`, `UpgradeBitCastInst`, `UpgradeBitCastExpr`, `UpgradeDebugInfo`, `copyModuleAttrToFunctions`, `upgradeInstructionLoopAttachment`, `UpgradeDataLayoutString`, `UpgradeAttributes`, `UpgradeOperandBundles`, plus helper `mayBeOldLoopAttachmentTag`.
- Dependencies: broad forward declarations across IR, metadata, globals, operand bundles, and `AttrBuilder`.
- Integration role: compatibility layer between old serialized IR conventions and current in-memory IR semantics. Many routines target ABI-relevant or codegen-relevant constructs such as intrinsics, attributes, datalayouts, address-space casts, and module flags.
- Risks: upgrades can rewrite both declarations and use sites; some functions may replace calls with non-call instructions or drop stale debug info; partial upgrade ordering matters because module/function/call metadata can interact.
- Study notes: this header is a map of upgrade categories. Intrinsics, attributes, datalayout, metadata, and operand bundles are all handled independently, so studying implementation should follow those buckets rather than this declaration order.
