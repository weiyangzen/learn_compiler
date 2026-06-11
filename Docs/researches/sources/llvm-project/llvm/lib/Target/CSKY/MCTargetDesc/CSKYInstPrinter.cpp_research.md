# Research: sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYInstPrinter.cpp

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYInstPrinter.cpp`
- Purpose: prints `MCInst` objects as CSKY assembly syntax, with alias handling and objdump-style options.
- Important symbols/configuration: CLI options `csky-no-aliases` and `csky-arch-reg-names`, `applyTargetSpecificCLOption`, `printInst`, `printOperand`, `printConstpool`, `printCSKYSymbolOperand`, `printPSRFlag`, `printRegisterSeq`, `printRegisterList`, and `printFPR`.
- Dependencies: generated asm writer, `CSKYBaseInfo`, `CSKYMCAsmInfo`, register tables, and subtarget feature bits.
- Integration role: main assembly pretty-printer for both direct asm output and disassembly formatting. It decides ABI-vs-architectural register names, branch-immediate address formatting, and pretty printing for custom operand forms like reg lists and constant pools.
- Risks: output behavior depends on `PrintBranchImmAsAddress`, `ArchRegNames`, and `ABIRegNames`; tooling differences can come from printer state rather than decode differences. JAVA-mode register renaming for `R23-R25` is hardcoded.
- Study notes: `printRegisterList` reveals the packed encoding shape used by push/pop-style register masks.
