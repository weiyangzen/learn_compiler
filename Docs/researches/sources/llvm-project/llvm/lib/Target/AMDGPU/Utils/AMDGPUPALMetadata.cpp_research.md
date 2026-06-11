# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUPALMetadata.cpp

Source group: `group-006465-da5d1a993a45`
Grouped report: `Docs/researches/groups/group-006465-da5d1a993a45_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUPALMetadata.cpp`
Purpose: implementation of PAL metadata accumulation, mutation, serialization, and deserialization for AMDGPU, supporting both legacy register-pair metadata and newer MsgPack/YAML-backed metadata.

- `readFromIR` recognizes two frontend-provided IR metadata formats: new `amdgpu.pal.metadata.msgpack` blobs and old `amdgpu.pal.metadata` key/value tuples. It sets `BlobType` accordingly, defaulting to MsgPack when no legacy metadata exists.
- Blob I/O is split by format: `setFromBlob`, `setFromLegacyBlob`, `setFromMsgPackBlob`, `toLegacyBlob`, and `toMsgPackBlob`. Legacy format is linear little-endian register/value pairs; new format relies on `msgpack::Document`.
- Stage/register routing is encoded through helpers like `getStageName`, `getRsrc1Reg`, and `getScratchSizeKey`, then exposed via mutators such as `setRsrc1`, `setRsrc2`, `setNumUsedVgprs`, `setScratchSize`, `setEntryPoint`, `setWave32`, and function-level setters for stack/LDS/register counts.
- `setRegister(unsigned, const MCExpr*, MCContext&)` is the most delicate path: it OR-combines multiple symbolic writes using `MCBinaryExpr::createOr`, caches expressions in `REM`, and hands final node assignment to `DelayedExprs`.
- `toString` emits assembler directives. Legacy output is a flat `.amdgpu_pal_metadata`-style register list; MsgPack output is YAML between begin/end directives, temporarily rewriting numeric register keys into annotated `"0x... (NAME)"` strings for readability.
- Internal document-navigation helpers (`refRegisters`, `getRegisters`, `refShaderFunctions`, `refComputeRegisters`, `refGraphicsRegisters`, `refHwStage`, `getHwStage`) define the MsgPack schema shape under `amdpal.pipelines[0]`.
- Version handling is lazy: `getPALVersion` looks up `amdpal.version`, caches the node, and defaults to PAL `2.6` if missing. `setEntryPoint` changes behavior for PAL `>= 3.6`.
- Integration role: this is the backend’s PAL metadata assembler. It sits between IR metadata, backend resource computations, MC expressions, and the final `.note`/asm emission path.
- Risks: format duality adds complexity. Some writes are intentionally ignored in new format for pseudo-registers `>= 0x10000000`. `DelayedExprs.resolveDelayedExpressions()` may leave emission incomplete; `ResolvedAll` tracks that, but callers must check `resolvedAllMCExpr()` if they care. The huge register-name table is manual and can drift.
- Study notes: follow the lifecycle: `readFromIR`/`setFromBlob` -> mutation via setters -> `toString` or `toBlob`. The MsgPack schema helpers are the best place to understand how PAL metadata is organized.
