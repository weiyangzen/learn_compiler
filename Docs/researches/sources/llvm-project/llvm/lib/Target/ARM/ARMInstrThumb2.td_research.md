# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMInstrThumb2.td

Source group: `group-006480-441dcfa8f68d`
Grouped report: `Docs/researches/groups/group-006480-441dcfa8f68d_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrThumb2.td`

- **Purpose:** TableGen source for LLVM ARM Thumb-2 instruction support. It defines operand kinds, addressing modes, instruction encodings, selection patterns, assembler/disassembler aliases, pseudo-instructions, and feature-gated ARMv7/v8/v8.1-M extensions for the Thumb backend.

- **Important symbols/configuration:**
  - Operand and asm classes set parser/printer/decoder/encoder hooks, e.g. `it_pred`, `it_mask`, `t2_shift_imm`, `t2_so_imm`, `t2_so_reg`, `imm0_4095`, `pred_noal`.
  - Addressing modes are heavily normalized into reusable `MemOperand` forms such as `t2addrmode_imm12`, `t2addrmode_imm8[_pre]`, `t2addrmode_imm8s4`, `t2addrmode_so_reg`, `addrmode_tbb/tbh`, and exclusive/acquire-release forms.
  - Core encoding helper classes (`T2OneRegImm`, `T2TwoRegImm`, `T2ThreeReg`, `T2MulLong`, etc.) centralize bitfield placement for 32-bit Thumb encodings.
  - Multiclasses generate large instruction families:
    - ALU/binops: `T2I_bin_irs`, `T2I_bin_w_irs`, `T2I_bin_ii12rs`, `T2I_adde_sube_irs`
    - shifts/tests/loads/stores: `T2I_sh_ir`, `T2I_cmp_irs`, `T2I_ld`, `T2I_st`
    - preload, multiple load/store, coprocessor, low-overhead loops, conditional select.
  - Feature predicates drive ISA availability: `IsThumb2`, `HasDSP`, `HasV8MBaseline`, `HasAcquireRelease`, `HasV7Clrex`, `HasCRC`, `HasV8_1MMainline`, `HasLOB`, `HasPACBTI`, `HasVirtualization`, `HasTrustZone`, `Has8MSecExt`.

- **Dependencies visible in this file:**
  - Backend helper APIs and decoder/printer hooks referenced by name, e.g. `ARM_AM::getT2SOImmVal`, `DecodeT2SOImm`, `SelectT2AddrModeImm8`, `getT2AdrLabelOpValue`, `printT2AddrModeImm8Operand`.
  - Many classes and register classes are assumed from other ARM TableGen files: `T2I`, `Thumb2I`, `T2XI`, `GPR`, `GPRnopc`, `rGPR`, `GPRsp`, `ZR`, itineraries like `IIC_iALUi`, and sched models like `WriteALU`.
  - Uses SelectionDAG nodes/intrinsics (`ARMaddc`, `ARMcmov`, `ldrex_*`, `int_arm_*`, `ARMISD::WLS`, etc.) to bind codegen patterns to Thumb-2 machine instructions.

- **Integration role:**
  - This is a central ISA description file for Thumb-2 ARM codegen and MC layers.
  - It links frontend IR/legalized DAG operations to concrete Thumb-2 encodings, while also defining the textual assembly surface and disassembly behavior.
  - Pseudos such as `t2MOVi32imm`, low-overhead loop pseudos, conditional-move pseudos, SJLJ EH pseudos, and speculation barrier pseudos indicate later lowering/custom inserter passes are required.

- **Notable content areas:**
  - Full load/store matrix: immediate, register-offset, literal, pre/post-indexed, doubleword, acquire/release, exclusive, atomic-friendly patterns.
  - ALU coverage includes add/sub/adc/sbc/rsb, compares, shifts, bitfield ops (`BFC/BFI/SBFX/UBFX`), sign/zero-extend, saturating DSP ops, multiply/multiply-accumulate variants, division, CRC, barriers, and system instructions.
  - ARMv8.1-M additions are present: low-overhead loop ops (`WLS/DLS/LE/BF/BFL`), conditional selects (`CSEL/CSINC/CSINV/CSNEG`), PACBTI-related instructions, and security instructions (`SG`, `TT*`).

- **Risks / correctness hotspots:**
  - Alias and substitution density is very high; mnemonic overlap (`add/sub`, `mov/mvn`, `and/bic`, `orr/orn`, literal `ldr`) can create subtle assembly matching or disassembly precedence issues.
  - Many definitions rely on `UNPREDICTABLE` bit masks, exact regclass exclusions (`nopc`, `nosp`), or feature gating; small edits can silently broaden illegal encodings.
  - Several operations are intentionally pseudo-only or disassembly-only; breaking their lowering path would not be caught from this file alone.
  - Some comments document architectural corner cases, e.g. ORR bit-15 reuse in v8.1-M, `UXTB16` FIXME, and compare/add canonicalization through negated/complemented immediates.

- **Study notes:**
  - Read top-down by abstraction: operands/addressing modes -> encoding helper classes -> multiclasses -> concrete `defm/def` expansions -> alias/pattern cleanup at the end.
  - For a specific mnemonic, inspect all of: real instruction defs, `Pat`/`T2Pat`, `InstAlias`/`t2InstSubst`, and feature predicates; behavior is often split across all four.
  - The file is both ISA spec and codegen rulebook; immediate transforms like `*_XFORM` and operand matchers are key to understanding why one mnemonic can assemble/select through another encoding.
