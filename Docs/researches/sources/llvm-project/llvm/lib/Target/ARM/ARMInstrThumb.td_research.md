# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMInstrThumb.td

Source group: `group-006479-3f74bfe5e606`
Grouped report: `Docs/researches/groups/group-006479-3f74bfe5e606_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrThumb.td`
This TableGen source defines Thumb/Thumb-1 instruction-selection and encoding metadata for LLVM’s ARM backend. It covers Thumb-specific DAG nodes, immediate/addressing operands, concrete instruction encodings, pseudo-instructions, asm aliases, and SelectionDAG patterns that map LLVM IR / ARMISD nodes onto Thumb machine instructions. Its role is central: it is one of the backend specification files that drives assembly parsing/printing, encoding/decoding, pattern matching, pseudo expansion, scheduling classes, and register/flag side effects for Thumb mode.

Important symbols and configuration:
- Thumb-specific DAG/interface nodes:
  - `ARMtsecall` models CMSE non-secure calls.
  - `AddLikeOrOp` inspects parent context to allow `or` to select to `add` when overflow is known impossible.
  - many `PatLeaf`/`SDNodeXForm` helpers such as `imm_sr`, `thumb_immshifted`, `thumb_immshifted_val`, `thumb_immshifted_shamt`, `thumb_imm256_510_addend`.
- Operand / asm parser classes:
  - branch and PC-relative operands: `t_brtarget`, `thumb_br_target`, `thumb_bl_target`, `thumb_blx_target`, `thumb_bcc_target`, `thumb_cb_target`, `t_adrlabel`.
  - memory operands: `t_addrmode_pc`, `t_addrmode_rr`, `t_addrmode_rr_sext`, scaled reg+imm forms `t_addrmode_is1/is2/is4`, and `t_addrmode_sp`.
  - special immediates for scaled SP and shift amounts: `t_imm0_1020s4`, `t_imm0_508s4`, `imm_sr`.
- Encoding helper classes structure much of the file:
  - `T1SystemEncoding`, `T1pIDPEncode`, `T1pIMiscEncode`, `T1sIDPEncode`, `T1sIGenEncode`, `T1sIGenEncodeImm`, `T1sItDPEncode`, `T1sItGenEncodeImm`.
- Predicates and feature gates are pervasive:
  - `IsThumb`, `IsThumb1Only`, `IsThumb2`, `HasV5T`, `HasV6`, `HasV6M`, `HasV8`, `Has8MSecExt`, `IsNotMClass`, `IsWindows`, `DontUseMovt`, `GenExecuteOnly`, `SLSBLRMitigation`, `NoSLSBLRMitigation`.
  - These are the main configuration surface controlling which encodings/pseudos/patterns exist for a given subtarget.

Dependencies visible in the file:
- Heavily depends on ARM backend infrastructure defined elsewhere: register classes (`tGPR`, `GPR`, `GPRsp`, `LR`, `PC`, `CPSR`), generic instruction templates (`T1I`, `T1pI`, `T1sI`, `TI`, `TIx2`, `PseudoInst`, `tPseudoExpand`, etc.), and ARM-specific DAG nodes like `ARMcall`, `ARMcallseq_start`, `ARMWrapper`, `ARMWrapperPIC`, `ARMpic_add`, `ARMthread_pointer`, `ARMeh_sjlj_*`.
- Uses backend C++ hooks by name for encoding, decoding, printing, and SelectionDAG address matching:
  - encoders/decoders such as `getThumbBLTargetOpValue`, `DecodeThumbAddrModeIS`, `DecodeThumbAddSPReg`, `DecodeThumbBROperand`.
  - selector callbacks such as `SelectThumbAddrModeRR`, `SelectThumbAddrModeImm5S1/S2/S4`, `SelectThumbAddrModeSP`, `SelectAddLikeOr`.
  - immediate analysis helpers from `ARM_AM::isThumbImmShiftedVal`, `getThumbImmNonShiftedVal`, `getThumbImmValShift`.
- Scheduling integration is explicit through `Sched<[...]>` and itinerary classes like `IIC_iALUr`, `IIC_Br`, `IIC_iLoad_i`.

Integration role:
- Defines core Thumb control-flow instructions: `tBX`, `tBL`, `tBLXi`, `tBLXr`, `tB`, `tBcc`, tail-call pseudos, `tSVC`, `tTRAP`, return pseudos.
- Defines load/store matrix for register-offset and immediate-offset forms using multiclasses:
  - `thumb_ld_rr_ri_enc` and `thumb_st_rr_ri_enc` generate `tLDR`, `tLDRB`, `tLDRH`, `tSTR`, `tSTRB`, `tSTRH` reg/reg and reg/imm variants.
- Defines multiple-register and stack operations: `tLDMIA`, `tSTMIA_UPD`, `tPOP`, `tPUSH`, plus merged/pop-return pseudos.
- Defines major arithmetic/data-processing instructions and aliases: `tADDi3/tADDi8/tADDrr`, `tSUBi3/tSUBi8/tSUBrr`, `tAND`, `tORR`, `tEOR`, `tMOVi8`, `tMOVr`, `tMOVSr`, shifts, compares, extensions, `tREV*`, `tMUL`.
- Includes important late-expansion pseudos for ABI/backend lowering:
  - stack adjustment pseudos, PIC materialization (`tPICADD`, `tLDRpci_pic`), TLS (`tTPsoft`), SJLJ exception handling, jump tables (`tTBB_JT`, `tTBH_JT`), compare-and-swap pseudos for `-O0`.
- Selection patterns are a major part of the file:
  - constant-pool/global/TLS/jump-table address materialization.
  - transforming some `or` to `add`.
  - converting extloads/zextloads/sextloads into the best Thumb-1 sequences.
  - handling large immediates with `mov`, `mvn`, `lsl`, `add`.
  - direct-call lowering and Thumb-specific atomic load/store fallback patterns.

Risks and notable design constraints visible here:
- Several comments document fragile coupling:
  - `t_addrmode_rrs*` relies on selector functions intentionally failing so reg+imm forms win; the file calls this “a horrible way” and “tight coupling”.
  - Thumb1 frame lowering around `tADDrSPi` is described as fragile and may need CPSR-clobbering fallback sequences.
  - `tADJCALLSTACKUP/DOWN` are marked `hasSideEffects` to stop DCE from deleting half of required pairs; this is explicitly a workaround for PEI assumptions.
- Alias/substitution complexity is high:
  - negative immediates are re-expressed via add/sub substitutions (`mod_imm*_neg`, `tInstSubst`), which is compact but easy to misread during debugging.
  - `movs` immediate is handled via alias because of explicit `tMOVSr`, another sign of encoding/assembly overlap complexity.
- Correctness depends on many external hooks and predicates:
  - parser/encoder/decoder/selector methods are string-linked, so renames or signature mismatches elsewhere can silently break generated backend behavior.
  - feature predicates strongly partition behavior; missing/incorrect subtarget flags could expose wrong encodings or patterns.
- Some behavior is intentionally pseudo-only / codegen-only:
  - `tMOVCCr_pseudo`, `tLDR_postidx`, SJLJ pseudos, `tLDRLIT_ga_*`, `tMOVi32imm`. These require later custom inserters or expansion passes, so failures may appear far from initial selection.
- Endianness-sensitive optimization is explicit:
  - stack extload folding to word `ldr` only applies under `IsLE`.

Study notes:
- Read this file in layers: operands/address modes first, then encoding helper classes, then instruction families, then bottom-of-file `Pat`/`T1Pat` mappings. That is the dependency direction.
- The multiclasses `thumb_ld_rr_ri_enc` / `thumb_st_rr_ri_enc` are the main compression mechanism for understanding load/store coverage.
- Distinguish real encodings vs pseudos vs aliases:
  - real instructions set `Inst{...}` fields.
  - pseudos often exist for register-allocation constraints, ABI modeling, or late expansion.
  - aliases/substs mainly shape assembly syntax and alternative spellings.
- Watch CPSR semantics carefully. Many Thumb-1 arithmetic forms have pseudo “S” variants (`tADDS*`, `tSUBS*`, `tSBCS`, `tRSBS`, `tLSLSri`) that depend on `hasPostISelHook` and later conversion.
- For backend tracing, the most important named external touchpoints are the `SelectThumbAddrMode*` selectors and the `Decode*` / `get*OpValue` hooks, because they connect TableGen definitions to C++ implementation.
