# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMRegisterInfo.td

Source group: `group-006483-70b0b19d7f61`
Grouped report: `Docs/researches/groups/group-006483-70b0b19d7f61_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMRegisterInfo.td`
- Purpose: canonical ARM register-file description for TableGen, covering physical registers, subregister indices, register classes, tuples, alt allocation orders, and ABI/debug numbering.
- Important symbols: base classes `ARMReg`/`ARMFReg`; subreg indices (`qsub_*`, `dsub_*`, `ssub_*`, `gsub_*`); core registers `R0`-`PC`; FP/NEON/MVE-visible registers `S*`, `D*`, `Q*`, `VPR`; status/control registers (`CPSR`, `APSR_NZCV`, `FPSCR*`); and a large class set such as `GPR`, `GPRnopc`, `rGPR`, `SPR`, `DPR`, `QPR`, `GPRPair`, `DPair`, `QQPR`.
- Dependencies: `ARMSystemRegister.td`, TableGen register/class machinery, LLVM value types, and `ARMSubtarget` hooks used inside `AltOrderSelect`.
- Integration role: source of generated register info used by asm/disasm, register allocation, DWARF register numbering, calling convention plumbing, and tuple/pseudo-register handling.
- Risks: multiple comments show backend code depends on exact numbering/layout, especially consecutive subreg indices; several classes are assembly-only or non-allocatable despite sharing encodings with real regs (`APSR`, `ZR`, `VPR`); visible mismatches are worth scrutiny, notably `DQuadSpc` using `Tuples3DSpc` and `QQQQPR` being described as 512-bit while declared with size `256`.
- Study notes: allocation-order logic is performance-sensitive and subtarget-dependent, especially for Thumb1, stride-4 VFP preferences, and MVE-aware Q-register ordering.
