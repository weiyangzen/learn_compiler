# Research: sources/llvm-project/llvm/lib/Target/ARC/TargetInfo/ARCTargetInfo.cpp

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/TargetInfo/ARCTargetInfo.cpp`
Registers the ARC target with LLVM’s `TargetRegistry`. `getTheARCTarget()` owns the singleton `Target`; `LLVMInitializeARCTargetInfo()` registers triple `Triple::arc` under name `"arc"`.

Integration:
- Earliest target-registration layer, required before MC/codegen registration can attach richer functionality.

Study note:
- This layer is intentionally minimal and target-identity only.
