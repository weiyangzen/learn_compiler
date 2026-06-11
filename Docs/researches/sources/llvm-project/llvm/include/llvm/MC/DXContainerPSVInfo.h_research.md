# Research: sources/llvm-project/llvm/include/llvm/MC/DXContainerPSVInfo.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/DXContainerPSVInfo.h`
Purpose: inspectable/editable representation of DXContainer PSV runtime info and shader signatures. Important symbols: `PSVSignatureElement`, `PSVRuntimeInfo` with resource/signature/mask tables plus `finalize`/`write`, and `Signature` for conventional signature chunks. Dependencies: DXContainer binary structs, `StringTableBuilder`, `Triple::EnvironmentType`, `SmallVector`, `array`. Integration role: sits between parsed/high-level shader metadata and serialized PSV blobs used by DXIL containers. Risks/study notes: API is explicitly called out as rough; many fields are low-level bitmask buffers rather than ergonomic abstractions, so callers must understand PSV layout/versioning.
