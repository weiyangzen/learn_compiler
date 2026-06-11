# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/BUFInstructions.td

Source group: `group-006446-b4db90263300`
Grouped report: `Docs/researches/groups/group-006446-b4db90263300_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/BUFInstructions.td`
- Purpose: this is the main TableGen source for AMDGPU buffer-memory instructions, covering `MUBUF`, `MTBUF`, scratch-buffer forms, direct/intrinsic selection patterns, per-generation encodings, mnemonic aliases, and searchable metadata tables.
- Core address-selection entry points are `ComplexPattern`s such as `MUBUFAddr64`, `MUBUFOffset`, `MUBUFScratchOffen`, `MUBUFScratchOffset`, and `BUFSOffset`; these connect SelectionDAG address forms to instruction variants.
- `BUFAddrKind` plus helpers like `getAddrName` normalize the five addressing modes (`Offset`, `OffEn`, `IdxEn`, `BothEn`, `Addr64`) used throughout pseudo/real instruction generation.
- `BUF_Pseudo` is the shared base for buffer pseudos. It centralizes flags such as `offen`, `idxen`, `addr64`, `lds`, cache-policy operand presence, `elements`, `IsBufferInv`, scheduling (`WriteVMEM`), and operand-table generation.
- `MTBUF_Pseudo`/`MUBUF_Pseudo` specialize that base. `MUBUF_Pseudo` adds `AsmMatchConverter = "cvtMubuf"` and `usesCustomInserter = 1`, signaling custom asm parsing/lowering behavior. `MTBUF_Pseudo` derives `BaseOpcode` from format-normalized names.
- Large multiclass families generate the instruction matrix:
  - loads/stores: `MUBUF_Pseudo_Loads`, `MUBUF_Pseudo_Stores`, `MTBUF_Pseudo_Loads`, `MTBUF_Pseudo_Stores`
  - atomics: `MUBUF_Pseudo_Atomics_NO_RTN`, `_RTN`, and combined `_Atomics`
  - true16/D16 variants: `*_t16`, `True16Predicate`, `True16D16Table`
  - LDS-buffer and scratch/private-memory forms via dedicated load/store pattern multiclasses.
- Pattern coverage is extensive: generic `load_global`/`store_global`, sign/zero-ext byte/short loads, scratch/private access, formatted buffer intrinsics (`SIbuffer_*`, `SItbuffer_*`), TFE forms, and atomic DAG nodes all lower through this file.
- Subtarget gating is pervasive and semantically important: examples include `HasFormattedMUBUFInsts`, `HasMTBUFInsts`, `HasPackedD16VMem`, `HasUnpackedD16VMem`, `HasD16LoadStore`, `HasUnrestrictedSOffset`, `isGFX6...isGFX13`, `HasAtomic*` feature predicates. The same logical opcode often expands into different encodings or names by generation.
- Encoding definitions are split by ISA family:
  - legacy 64-bit encodings for GFX6/7/8/9/10/11 with family-specific bit assignments,
  - `VBUFFER_Real` 96-bit encodings for GFX12/GFX13,
  - separate handling for MUBUF vs MTBUF and for renamed mnemonics on newer ISAs.
- Alias classes (`Mnem_gfx11_gfx12`, `Mnem_gfx13`, etc.) preserve assembler compatibility across renamed instructions like `buffer_load_b32` vs older pseudo names.
- `MUBUFInfoTable` / `MTBUFInfoTable` and their `SearchIndex` definitions generate searchable metadata keyed by opcode or `(BaseOpcode, elements)`. Integration role: consumers can recover instruction properties without re-encoding TableGen logic manually.
- Main risks:
  - the file is highly combinatorial; small flag changes can silently affect hundreds of generated opcodes/patterns,
  - naming conventions (`NAME`, suffixes like `_OFFSET`, `_VBUFFER`, `_RTN`, `_TFE`) are load-bearing,
  - generation-specific aliasing/renaming makes round-trip asm/disasm fragile,
  - cache-policy and D16/true16 feature interactions are easy places for regressions.
- Study notes: start from `BUF_Pseudo`, then trace one family end-to-end (for example `BUFFER_LOAD_DWORD`) through pseudo generation, DAG patterns, real encodings, and `MUBUFInfoTable`; that reveals the overall architecture.
