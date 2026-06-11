# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYRegisterInfo.td

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYRegisterInfo.td`
- Purpose: TableGen source for CSKY GPR/FPR register definitions, register tuples, alt names, DWARF numbers, and register classes.
- Important symbols/configuration: defines GPRs `R0`-`R31`, pseudo `R32` for tuple formation, carry register `C`, subregister indices, floating registers `F*_32/_64/_128`, tuple class `GPRTuple`, and classes `GPR`, `sGPR`, `mGPR`, `GPRSP`, `GPRPair`, `CARRY`, `FPR32/64/128`, and short variants.
- Dependencies: consumed by generated register info, disassembler decode tables, inst printer naming, and register-class constraints in TableGen instruction files.
- Integration role: this is the canonical register model for the entire backend. Allocation preference order is encoded directly in register-class member ordering, which matters for code quality.
- Risks: alt names are ABI-visible and also used by the printer/parser. The comment about `CSKYFReg64` aliasing 32-bit subregs is important: parser/coercion logic elsewhere must compensate for overlapping names.
- Study notes: pay attention to class membership boundaries: `mGPR` is `R0-R7`, `sGPR` is `R0-R15` with ABI-oriented ordering, and `GPRPair` is built from sliding tuples rather than explicit pair regs.
