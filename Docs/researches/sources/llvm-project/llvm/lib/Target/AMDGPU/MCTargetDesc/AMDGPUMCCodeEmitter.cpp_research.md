# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCCodeEmitter.cpp

Source group: `group-006451-1610ab9d349b`
Grouped report: `Docs/researches/groups/group-006451-1610ab9d349b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCCodeEmitter.cpp`
- Purpose: encodes AMDGPU `MCInst` objects into machine-code bytes and fixups, including AMDGPU-specific inline literal encodings, operand encodings, and post-encoding patchups.
- Important symbols/config:
  - `encodeInstruction()` drives tblgen-generated `getBinaryCodeForInstr`, writes encoded bytes, appends NSA extra address bytes, and emits trailing literal payloads.
  - Literal encoding helpers: `getIntInlineImmEncoding`, `getLit16Encoding`, `getLitBF16Encoding`, `getLit32Encoding`, `getLit64Encoding`, `getLitEncoding`.
  - Operand encoders: `getMachineOpValue*`, `getSOPPBrEncoding`, `getSMEMOffsetEncoding`, `getSDWASrcEncoding`, `getSDWAVopcDstEncoding`, `getAVOperandEncoding`.
  - Post-encode helpers: `postEncodeVOP3` zero-fill unused source fields on GFX10+, `postEncodeVOPCX` forces implied `EXEC` dst for promoted compare-with-exec forms.
  - Includes generated emitter logic via `AMDGPUGenMCCodeEmitter.inc`.
- Dependencies: MC code-emitter APIs, `AMDGPUMCExpr`, `AMDGPUFixupKinds`, `SIDefines`, `AMDGPUBaseInfo`, register info/descriptor tables.
- Integration role: critical MC backend stage translating parsed/selected instructions into exact hardware binary encodings and relocations.
- Risks:
  - Literal encoding rules are dense and subtarget-sensitive; any mismatch with printer/parser semantics breaks round-trip or accepts illegal inline constants.
  - NSA emission and mandatory literal handling add variable-length encoding behavior that is easy to get wrong.
  - Register encoding rules depend on AMDGPU hardware encoding bit layouts (`HWEncoding::*`), so ISA updates require careful auditing.
- Study notes: study in three passes: literal encodings, operand encodings, then `encodeInstruction()` control flow.
