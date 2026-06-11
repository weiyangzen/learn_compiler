# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64CallingConvention.cpp

Source group: `group-006398-2a760be881a2`
Grouped report: `Docs/researches/groups/group-006398-2a760be881a2_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64CallingConvention.cpp`
- **Purpose:** custom calling-convention helpers used by the generated AArch64 CC tables, mainly for consecutive-register aggregate blocks and Darwin vararg stack layout.
- **Key symbols/config:** register lists `XRegList`, `HRegList`, `SRegList`, `DRegList`, `QRegList`, `ZRegList`, `PRegList`; helpers `finishStackBlock`, `CC_AArch64_Custom_Stack_Block`, `CC_AArch64_Custom_Block`; generated rules are pulled in via `AArch64GenCallingConv.inc`.
- **Dependencies/integration:** uses `CCState`, `CCValAssign`, `AArch64Subtarget`, `AArch64TargetLowering`, and `DataLayout`; these helpers are invoked from TableGen-generated CC handlers declared in the `.td` file.
- **Behavior highlights:** tries to allocate contiguous register blocks for `[N x Ty]`-style broken-down members; if that fails, spills the whole block with ABI-specific slot alignment; scalable vector tuples get special handling by temporarily reserving all Z/P regs and reinvoking the generated assigner to force indirect passing.
- **Risks:** the scalable-vector fallback is delicate because it mutates `ArgFlags` and register allocation state to avoid recursive re-entry; Darwin ILP32 packing of `[N x i32]` into X registers uses `ZExt`/`AExtUpper` conventions that are easy to misread.
- **Study notes:** read this together with the `CCIfConsecutiveRegs<CCCustom<...>>` hooks in `AArch64CallingConvention.td`; this file explains the cases TableGen alone cannot express.
