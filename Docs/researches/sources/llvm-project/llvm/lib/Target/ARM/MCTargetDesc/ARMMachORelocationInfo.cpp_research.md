# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMachORelocationInfo.cpp

Source group: `group-006489-2afecae6cba2`
Grouped report: `Docs/researches/groups/group-006489-2afecae6cba2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMachORelocationInfo.cpp`
- Purpose: Mach-O-specific `MCRelocationInfo` subclass that interprets ARM disassembler C API variant kinds.
- Important symbol: `ARMMachORelocationInfo::createExprForCAPIVariantKind`, which maps `LLVMDisassembler_VariantKind_ARM_HI16` / `_LO16` to ARM-specific `MCExpr` wrappers via `ARM::createUpper16` / `createLower16`.
- Dependencies: `ARMMCAsmInfo.h` for ARM expr constructors, `ARMMCTargetDesc.h`, LLVM C disassembler variant constants, `MCExpr`.
- Integration role: used by Mach-O disassembly/relocation tooling so variant-tagged symbolic references are reconstructed as the right ARM relocation expressions.
- Risks: only handles HI16/LO16 explicitly; all other kinds fall back to generic behavior. If additional ARM Mach-O variant kinds are introduced, they must be added here.
- Study notes: this is a narrow adapter layer, not the relocation writer itself. Pair it with `ARMMachObjectWriter.cpp` to understand both decode-side and encode-side Mach-O relocation handling.
