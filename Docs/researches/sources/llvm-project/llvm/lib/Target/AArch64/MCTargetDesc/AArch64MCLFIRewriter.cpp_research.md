# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCLFIRewriter.cpp

Source group: `group-006426-1ff156981943`
Grouped report: `Docs/researches/groups/group-006426-1ff156981943_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCLFIRewriter.cpp`
- **Purpose / symbols:** Implements AArch64-specific LFI sandbox rewriting on MC instructions. It reserves `X25`-`X28`, rewrites indirect branches and non-LR returns through a masked address register, interposes `svc`, virtualizes `TPIDR_EL0` reads/writes through a context block, and rejects privileged TP access or reserved-register modification.
- **Dependencies / integration:** Uses `MCLFIRewriter`, `MCStreamer`, `MCSubtargetInfo`, `AArch64AddressingModes`, and opcode/register enums from `AArch64MCTargetDesc`. Registered in target init so MC pipelines can transparently rewrite instructions before final emission.
- **Risks / study notes:** Security correctness dominates here: the comments explicitly tie rewrite behavior to size accounting elsewhere (`AArch64InstrInfo::getLFIInstSizeInBytes`). The recursion guard and helper emitters (`emitAddMask`, `emitMov`, `emitBranch`) are key study points because any missed instruction shape could escape sandboxing.
