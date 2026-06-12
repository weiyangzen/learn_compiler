# Research: sources/llvm-project/lldb/source/Plugins/Instruction/ARM/EmulateInstructionARM.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f28c214357d4_0001: lines 1-8500
- chunk_494bd78e8b94_0002: lines 8501-14492

## Synthesized Findings

### chunk_f28c214357d4_0001 lines 1-8500

# Chunk Research: chunk_f28c214357d4_0001

Source path: `sources/llvm-project/lldb/source/Plugins/Instruction/ARM/EmulateInstructionARM.cpp`
Line range: 1-8500

## Scope

This chunk covers the start of LLDB's ARM instruction emulator implementation: plugin registration, ARM/Thumb register metadata helpers, IT block state handling, architecture feature masks, frame-pointer selection, and a large first tranche of instruction emulation handlers. The visible instruction handlers include stack prologue/epilogue forms, branches, supervisor calls, arithmetic/logical data-processing instructions, shifts, load/store multiple, word/byte/halfword load/store forms, signed load forms, and sign-extension operations. The chunk ends after the declaration and pseudocode preface of `EmulateInstructionARM::EmulateUXTB`, before its decoding and side effects are visible.

## APIs And Entry Points

- `GetARMDWARFRegisterInfo(unsigned reg_num)` builds `RegisterInfo` for ARM DWARF register numbers, including core registers, CPSR/SPSR, banked registers, FPA, Intel wireless MMX, VFP `s`/`d`, and NEON `q` registers. It assigns DWARF kind numbers, byte size, format, encoding, display names, alternate names, and generic register aliases for `pc`, `sp`, `fp`, `ra`, and flags.
- `ITSession::{InitIT, ITAdvance, InITBlock, LastInITBlock, GetCond}` manages Thumb IT state from the IT mask, validates condition/mask combinations, advances state after instructions, and exposes current condition bits.
- Plugin lifecycle and construction APIs are implemented by `Initialize`, `Terminate`, `GetPluginDescriptionStatic`, `CreateInstance`, and `SetTargetTriple`. They register the LLDB instruction plugin and accept only ARM or Thumb triples for supported instruction emulation types.
- Register-facing APIs include `GetRegisterInfo`, `GetFramePointerRegisterNumber`, and `GetFramePointerDWARFRegisterNumber`. Generic LLDB register kinds are normalized to ARM DWARF numbers, and frame-pointer choice depends on Android, Apple OS/vendor, Windows, and current opcode mode.
- Helper APIs visible in this chunk include `WriteBits32UnknownToMemory` and `WriteBits32Unknown`, plus many calls into class helpers defined later or in headers: `ConditionPassed`, `BadReg`, `ArchVersion`, `ReadCoreReg`, `WriteCoreReg`, `WriteCoreRegOptionalFlags`, `WriteFlags`, `BranchWritePC`, `BXWritePC`, `LoadWritePC`, `ALUWritePC`, `CurrentInstrSet`, `SelectInstrSet`, `UnalignedSupport`, and `AddWithCarry`.
- Instruction handlers in this range are all `bool EmulateInstructionARM::Emulate*` APIs accepting an opcode and `ARMEncoding`. They return `false` for decode failures, unsupported encodings, or ARM architectural UNPREDICTABLE/UNDEFINED cases, and return `true` when the instruction is either executed or conditionally skipped.

## Control Flow

Most handlers follow a repeated control-flow pattern:

1. Check `ConditionPassed(opcode)` where the instruction is conditionally executed.
2. Decode source/destination registers, immediates, addressing mode bits, writeback/index/add flags, shifts, and setflags from the opcode according to `ARMEncoding`.
3. Reject unsupported encodings and architectural invalid cases with `return false`.
4. Read operand registers or memory through LLDB emulation APIs.
5. Compute result/address/target using ARM helpers such as `Bits32`, `Bit32`, `BitIsSet`, `BitCount`, `ARMExpandImm`, `ThumbExpandImm`, `DecodeImmShift*`, `Shift`, `Shift_C`, `ROR`, `SignExtend`, and `AddWithCarry`.
6. Write register, flag, memory, stack-pointer, frame-pointer, or PC side effects through an `EmulateInstruction::Context`.

Key control-flow groups:

- Stack handlers `EmulatePUSH`, `EmulatePOP`, `EmulateVPUSH`, and `EmulateVPOP` decode register lists, walk registers in architectural order, read/write memory at SP-derived addresses, and adjust SP afterward. POP with PC delegates to `LoadWritePC`.
- Frame setup helpers `EmulateADDRdSPImm`, `EmulateMOVRdSP`, `EmulateSUBR7IPImm`, `EmulateSUBIPSPImm`, `EmulateADDSPImm`, `EmulateADDSPRm`, and `EmulateSUBSPImm` compute SP/IP-relative values and tag context as stack adjustment, frame-pointer setup, or generic register-plus-offset.
- Branch handlers `EmulateB`, `EmulateCB`, `EmulateTB`, `EmulateBLXImmediate`, `EmulateBLXRm`, `EmulateBXRm`, and `EmulateBXJRm` decode immediates/register targets, enforce IT-block restrictions, set LR where required, switch instruction set for BLX/BX-style instructions, and update PC through branch helpers. `EmulateBXJRm` explicitly treats Jazelle entry as failed and falls back to BX-like behavior.
- Arithmetic/logical handlers such as ADD, ADC, AND, BIC, CMN, CMP, MOV, MVN, and MUL decode ARM/Thumb forms, perform arithmetic or bitwise operations, and optionally update flags. Cases where ARM pseudocode redirects to comparison/test or `SUBS PC, LR` families often call another handler or return unsupported.
- Shift wrappers `EmulateASRImm`, `EmulateASRReg`, `EmulateLSLImm`, `EmulateLSLReg`, `EmulateLSRImm`, `EmulateLSRReg`, `EmulateRORImm`, `EmulateRORReg`, and `EmulateRRX` dispatch into shared `EmulateShiftImm` or `EmulateShiftReg` with the requested shifter type.
- Multiple load/store handlers `EmulateLDM`, `EmulateLDMDA`, `EmulateLDMDB`, `EmulateLDMIB`, `EmulateSTM`, `EmulateSTMDA`, `EmulateSTMDB`, and `EmulateSTMIB` compute base addresses for increment/decrement before/after addressing, iterate register lists, handle PC loads/stores specially, and write back base registers or unknown values when architecture specifies unknown base behavior.
- Single-register memory handlers cover `LDRRtPCRelative`, `LDRRtRnImm`, `LDRImmediateARM`, `LDRRegister`, `STRRtSP`, `STRThumb`, `STRRegister`, `STRBThumb`, `STRHRegister`, `LDRB*`, `LDRH*`, `LDRSB*`, and `LDRSH*`. They compute address from base, PC, immediate, or shifted register offsets, perform aligned/unaligned checks, and apply zero/sign extension where needed.
- `EmulateSXTB` and `EmulateSXTH` decode optional rotations, rotate source registers, sign-extend byte/halfword fields, and write destination registers.

## State And Side Effects

- Main mutable emulator state visible here is `m_opcode_cpsr`, `m_new_inst_cpsr`, `m_opcode_mode`, `m_arch`, `m_it_session`, and `m_ignore_conditions`.
- IT state is maintained by `ITSession::ITState` and `ITSession::ITCounter`; `EmulateIT` initializes it from opcode low bits.
- Register state is read and written through LLDB register APIs using DWARF and generic register kinds. PC writes go through `BranchWritePC`, `BXWritePC`, `LoadWritePC`, or `ALUWritePC` rather than direct generic register writes in most control-flow cases.
- Flag state is updated either through `WriteCoreRegOptionalFlags`, `WriteFlags`, or direct construction of `m_new_inst_cpsr` in `EmulateMUL`.
- Memory state is changed by `MemAWrite`, `MemUWrite`, and read by `MemARead`, `MemURead`. Context types distinguish stack push/pop, register load/store, base-register adjustment, relative branches, supervisor calls, random/unknown writes, arithmetic, immediate writes, and frame-pointer setup.
- SP writeback is usually marked with `eContextAdjustStackPointer`; non-SP base writeback uses `eContextAdjustBaseRegister`; frame-pointer writes use `eContextSetFramePointer` when destination matches the selected frame pointer.
- Unknown architectural results are represented by `WriteBits32Unknown` and `WriteBits32UnknownToMemory`, though their concrete behavior is noteworthy in the risks section.

## Dependencies

- Local header dependencies: `EmulateInstructionARM.h`, `EmulationStateARM.h`, ARM DWARF register definitions, and ARM process utility helpers.
- LLDB framework dependencies: `PluginManager`, `Address`, `ArchSpec`, `UnwindPlan`, register and emulation APIs inherited from `EmulateInstruction`, and `EmulateInstruction::Context`.
- LLVM dependencies: `llvm::Triple` architecture/OS/vendor checks, `llvm::countr_zero`, `llvm::SignExtend32`, and `llvm::SignExtend64`.
- ARM utility dependencies likely provided by included headers include bit manipulation (`Bits32`, `Bit32`, `SetBit32`, `SetBits32`, `BitIsSet`, `BitIsClear`, `BitCount`), immediate expansion (`ARMExpandImm`, `ARMExpandImm_C`, `ThumbExpandImm`, `ThumbExpandImm_C`, `ThumbImm7Scaled`, `ThumbImm8Scaled`, `ThumbImm12`), shift helpers (`DecodeImmShift`, `DecodeImmShiftARM`, `DecodeImmShiftThumb`, `Shift`, `Shift_C`, `ROR`), and CPSR constants.
- The file depends on later parts of the same source for opcode tables, decode selection, architecture setup, instruction reading/evaluation, condition evaluation, PC write helpers, arithmetic helper definitions, and remaining instruction handlers.

## Risks And Observations

- `WriteBits32Unknown(int n)` reads register `n` and writes the same value back under a random-bits context. This records an unknown-write context but does not actually randomize or poison the register value.
- `WriteBits32UnknownToMemory(addr_t address)` writes `rand()` with byte size `GetAddressByteSize()`. On ARM this is expected to be 4, but the helper name and pseudocode are explicitly 32-bit while the implementation is tied to address byte size.
- `EmulateMUL` comments say the low 32 bits are written, but the implementation writes `(0x0000ffff & result)`, which preserves only 16 bits.
- Several handlers call helpers that return `bool` without always checking the result in all branches visible here, for example some `LoadWritePC(context, data)` calls in `EmulateLDRImmediateARM` and `EmulateLDRRegister`, and some unknown write helpers in store paths.
- Several PC-relative literal contexts use branch-oriented or generic register-load context types inconsistently. This may be intentional for unwind/provenance reporting, but the context naming can blur load versus branch semantics.
- Some ARM architectural "SEE ..." cases are handled by redirecting to another emulator handler, while others are left as `return false` with comments such as PLD/PLI/unallocated memory hints not implemented. Decode table behavior outside this chunk determines whether these unsupported cases are reachable.
- Unaligned ARM word loads rotate data using `ROR(data, Bits32(address, 1, 0), &success)` in visible code, while the pseudocode says rotate by `8 * address<1:0>`. This should be checked against the helper contract; if `ROR` expects raw bit count, this is under-rotating.
- `EmulateSTMIB` rejects invalid base/list only when both `n == 15` and `BitCount(registers) < 1`; the pseudocode comment says either condition is unpredictable. This could allow invalid `n == 15` or empty register-list cases.
- Some loops over register lists use `i < 14`, excluding r14 from load/store multiple iteration despite comments saying `0 to 14`. PC bit handling is separate, but LR bit handling should be checked against architecture intent and later tests.
- The chunk has many duplicated addressing-mode implementations. This increases risk of small divergence between immediate/register/literal byte/halfword/signed variants, especially for writeback order, context type, and unaligned behavior.

## Unresolved Cross-Chunk References

- `EmulateUXTB` starts at line 8491 but is incomplete at the chunk boundary. Its decoding, rotation, zero-extension, destination write, and validation behavior continue in the next chunk.
- `EmulateUXTH`, `EmulateRFE`, EOR/ORR/RSB/RSC/SBC/SUB/TEQ/TST and many later scalar, doubleword, VFP, NEON, decode-table, and evaluator handlers are outside this range.
- Shared helpers called throughout this chunk are declared elsewhere or implemented later in the file: `ConditionPassed`, `CurrentCond`, `BadMode`, `CPSRWriteByInstr`, `BranchWritePC`, `BXWritePC`, `LoadWritePC`, `ALUWritePC`, `CurrentInstrSet`, `SelectInstrSet`, `UnalignedSupport`, `AddWithCarry`, `ReadCoreReg`, `WriteCoreRegOptionalFlags`, `WriteFlags`, and `EvaluateInstruction`.
- Opcode selection tables and architecture feature gating are not visible in this chunk, so it is unresolved which handler/encoding combinations are actually reachable for ARMv4-v8, VFP, and AdvancedSIMD feature masks.
- The interaction between IT advancement and instruction evaluation is not visible here. This chunk implements IT state and checks `InITBlock`/`LastInITBlock`, but the code that advances IT state after each instruction is later.


### chunk_494bd78e8b94_0002 lines 8501-14492

# Chunk Research: chunk_494bd78e8b94_0002

Source: `sources/llvm-project/lldb/source/Plugins/Instruction/ARM/EmulateInstructionARM.cpp`
Line range: 8501-14492

## Scope Note

This chunk starts inside `EmulateUXTB`; its function signature and leading pseudocode comments are immediately before the requested range at lines 8491-8500. The chunk then covers the rest of the instruction-emulation implementation, the ARM and Thumb opcode dispatch tables, architecture/setup/read/evaluate helpers, test support, function-entry unwind creation, and ARM single-step breakpoint sizing. The file ends at line 14492, so there are no later in-file implementation chunks.

## APIs Covered

- `EmulateUXTB` tail, `EmulateUXTH`: zero-extend byte/halfword after optional ROR, write destination core register with `eContextRegisterLoad`.
- `EmulateRFE`: return-from-exception load of CPSR and PC from memory, plus optional base writeback.
- Data-processing emulators: `EmulateEORImm`, `EmulateEORReg`, `EmulateORRImm`, `EmulateORRReg`, `EmulateRSBImm`, `EmulateRSBReg`, `EmulateRSCImm`, `EmulateRSCReg`, `EmulateSBCImm`, `EmulateSBCReg`, `EmulateSUBImmThumb`, `EmulateSUBImmARM`, `EmulateSUBSPReg`, `EmulateADDRegShift`, `EmulateSUBReg`.
- Flag-only test emulators: `EmulateTEQImm`, `EmulateTEQReg`, `EmulateTSTImm`, `EmulateTSTReg`.
- Memory/exclusive/data-pair emulators: `EmulateSTREX`, `EmulateSTRBImmARM`, `EmulateSTRImmARM`, `EmulateLDRDImmediate`, `EmulateLDRDRegister`, `EmulateSTRDImm`, `EmulateSTRDReg`.
- VFP/Advanced SIMD emulators: `EmulateVLDM`, `EmulateVSTM`, `EmulateVLDR`, `EmulateVSTR`, `EmulateVLD1Multiple`, `EmulateVLD1Single`, `EmulateVST1Multiple`, `EmulateVST1Single`, `EmulateVLD1SingleAll`.
- Exception-return helper: `EmulateSUBSPcLrEtc`.
- Decode dispatch APIs: `GetARMOpcodeForInstruction`, `GetThumbOpcodeForInstruction`.
- Architecture/instruction lifecycle APIs: `SetArchitecture`, `SetInstruction`, `ReadInstruction`, `EvaluateInstruction`, `GetInstructionCondition`, `TestEmulation`.
- Architectural helpers: `ArchVersion`, `ConditionPassed`, `CurrentCond`, `InITBlock`, `LastInITBlock`, `BadMode`, `CurrentModeIsPrivileged`, `CPSRWriteByInstr`, `BranchWritePC`, `BXWritePC`, `LoadWritePC`, `ALUWritePC`, `CurrentInstrSet`, `SelectInstrSet`, `UnalignedSupport`, `AddWithCarry`, `ReadCoreReg`, `WriteCoreRegOptionalFlags`, `WriteFlags`.
- Miscellaneous exported behavior: `CreateFunctionEntryUnwind` and `ARMSingleStepBreakpointLocationsPredictor::GetBreakpointSize`.

## Control Flow

Most instruction emulators follow a common pattern: check `ConditionPassed(opcode)`, decode encoding-specific fields with `Bits32`/`Bit32`, reject invalid or unpredictable encodings with `return false`, read core/extension registers or memory, compute the architectural result, populate an `EmulateInstruction::Context`, then write registers, flags, PC, or memory. If the condition fails, they generally return `true` without state changes.

Data-processing instructions decode ARM/Thumb immediate or shifted-register operands, often redirecting architecturally aliased encodings to other emulators. Examples include EOR-to-TEQ, ORR-to-MOV, SUB-to-CMP/ADR/SUB-SP, and PC-with-S handling to `EmulateSUBSPcLrEtc`. Arithmetic results use `AddWithCarry` for carry/overflow synthesis and `WriteCoreRegOptionalFlags` for ordinary register writes, PC writes, and optional APSR updates.

Memory instructions compute `offset_addr`, effective `address`, and optional writeback according to index/add/writeback bits. Loads use `MemARead` or `MemURead`, stores use `MemAWrite` or `MemUWrite`, and contexts distinguish stack-like operations, register loads/stores, base-register adjustment, and PC adjustment. Dual-register loads/stores perform two word transfers at `address` and `address + 4`.

VFP/Advanced SIMD flows decode register lists, element sizes, alignments, and writeback modes. `VLDM`/`VSTM` and `VLDR`/`VSTR` handle single (`S`) and double (`D`) registers, assembling or splitting 64-bit values with host target byte order. `VLD1`/`VST1` variants operate lane-by-lane over `D` registers with alignment checks and optional base writeback.

The dispatch tables are linear static arrays. `GetARMOpcodeForInstruction` and `GetThumbOpcodeForInstruction` return the first entry whose mask/value matches and whose `variants` include the active `arm_isa`. Table ordering is part of decode correctness; comments call out ambiguity-sensitive entries such as branch and RFE before broader LDM patterns.

`EvaluateInstruction` selects the table by `m_opcode_mode`, sets `m_ignore_conditions`, reads CPSR when needed, optionally snapshots PC, invokes the decoded member-function callback, advances ITSTATE for Thumb IT blocks, and auto-advances PC only if the callback did not change it.

## State and Side Effects

- Core state is read/written through LLDB register callbacks using both DWARF register numbers (`dwarf_r0`, `dwarf_sp`, `dwarf_pc`, `dwarf_cpsr`, `dwarf_s0`, `dwarf_d0`) and generic register IDs (`LLDB_REGNUM_GENERIC_PC`, `SP`, `RA`, `FLAGS`).
- `m_opcode_mode`, `m_opcode_cpsr`, `m_new_inst_cpsr`, `m_ignore_conditions`, `m_it_session`, `m_arch`, and `m_arm_isa` are the main internal state variables touched in this chunk.
- `CPSRWriteByInstr` mutates `m_opcode_cpsr` directly, while `WriteFlags` stages updates in `m_new_inst_cpsr` and writes generic flags only when changed.
- PC writes are centralized through `BranchWritePC`, `BXWritePC`, `LoadWritePC`, and `ALUWritePC`; `BXWritePC` can also stage/write CPSR T-bit changes and annotate context ISA.
- Memory side effects occur through `MemAWrite`/`MemUWrite`; load side effects include register writes and optional writeback.
- `TestEmulation` swaps callbacks to `EmulationStateARM` pseudo-memory/register hooks and compares post-emulation state to test data.

## Dependencies

- Bit and immediate helpers: `Bits32`, `Bit32`, `Bits64`, `BitIsSet`, `BitIsClear`, `SetBit32`, `UnsignedBits`, `ThumbExpandImm`, `ThumbExpandImm_C`, `ThumbImm12`, `ARMExpandImm`, `ARMExpandImm_C`.
- Shift/rotate helpers and enums: `ROR`, `Shift`, `Shift_C`, `DecodeImmShiftThumb`, `DecodeImmShiftARM`, `DecodeRegShift`, `ARM_ShifterType`, `SRType_LSL`.
- Register/memory APIs inherited from `EmulateInstruction`: `ReadRegisterUnsigned`, `WriteRegisterUnsigned`, `GetRegisterInfo`, `MemARead`, `MemAWrite`, `MemURead`, `MemUWrite`, context setters.
- ARM constants/enums: `ARMEncoding`, `Mode`, `ARMOpcode`, `ARMv*` variant masks, VFP/AdvancedSIMD feature masks, CPSR masks/positions, `SP_REG`, `LR_REG`, `PC_REG`.
- LLDB/LLVM types: `ArchSpec`, `Address`, `Target`, `Opcode`, `Stream`, `OptionValueDictionary`, `OptionValueSP`, `UnwindPlan`, `llvm::StringRef`, `llvm::Expected`, `llvm::createStringError`, `llvm::AddOverflow`, `llvm::Triple`.
- Earlier chunks define many callbacks referenced by the opcode tables, including push/pop, loads/stores, shifts, compares, branch helpers, MOV/MVN/BIC/ADC/ADD/AND/CMP/CMN, and stack-specific instructions.

## Risks and Notable Behaviors

- `EmulateSTREX` models exclusive monitors as always passing and appears to write the success status to `dwarf_r0 + t` instead of `dwarf_r0 + d`. Architecturally STREX should store the status in `Rd`; this is a likely behavioral defect.
- Several ARM paths call `EmulateSUBSPcLrEtc(opcode, encoding)` without returning its result in `EmulateSUBSPReg` and `EmulateSUBReg`. If those calls are intended as decode redirections, execution continues afterward, which may cause extra writes or failure masking.
- `EmulateVLD1Single` reads memory with `MemURead(context, address, esize, ...)` where `esize` is bits, while nearby code uses byte counts (`ebytes`). It also writes the modified vector to `dwarf_r0 + d` instead of `dwarf_d0 + d`, and combines with `masked_reg & element` rather than OR-ing the inserted element into the masked register. These are high-risk lane update issues.
- In `EmulateVLD1Single` and `EmulateVST1Single`, several checks named as `index_align<n> != '0'` use `BitIsClear(...)` to reject zero bits, which appears inverted relative to the comment.
- `EmulateVLD1Multiple` decodes `n = Bits32(opcode, 19, 15)`, a five-bit field, while adjacent VLD/VST variants use `Bits32(opcode, 19, 16)`. This can select an invalid core register number and likely diverges from the ARM encoding.
- `EmulateSUBSPcLrEtc` declares `code` but only initializes it for T1 and A1. The A2 register-form path sets `register_form = true` but does not assign `code`, so the later switch may read an uninitialized value.
- `EmulateSUBSPcLrEtc` cannot access SPSR and intentionally reads CPSR as a substitute before `CPSRWriteByInstr`; this is documented in-code as an emulation compromise and is architecturally incomplete for real exception return.
- Many contexts dereference `std::optional<RegisterInfo>` from `GetRegisterInfo` without checking engagement. If register metadata is missing, these paths can crash rather than returning `false`.
- `AddWithCarry` uses signed casts in carry-out calculations. The comments include a disabled unsigned-sum comparison; carry behavior should be validated against ARM edge cases.
- VFP/Advanced SIMD instructions do not call explicit VFP/SIMD enable checks despite pseudocode comments such as `CheckVFPEnabled(TRUE)` and `CheckAdvSIMDEnabled()`.
- Opcode table ordering is correctness-sensitive. Existing comments document some constraints, but adding broader masks before narrower aliases could silently alter decoding.

## Unresolved Cross-Chunk References

- The first part of `EmulateUXTB` is outside this chunk, including its signature and setup comments before line 8501.
- Many opcode-table callbacks point to implementations earlier in the file, outside this chunk: prologue/epilogue stack emulation, most ordinary load/store forms, branch forms, MOV/MVN/BIC/ADC/ADD/AND/CMP/CMN, and shift/rotate helpers.
- Helper declarations, constants, enums, register-number aliases, and class fields are in headers or earlier chunks, especially the definitions of `ARMOpcode`, `ARMEncoding`, CPSR masks, register constants, and `ITSession`.
- The real semantics of `MemARead`/`MemURead`, callback behavior, and `EmulateInstruction::Context` interpretation are external to this file or outside the requested range.
- Tests that exercise these exact instruction emulators are not visible in this chunk; `TestEmulation` provides harness behavior but not test cases.

