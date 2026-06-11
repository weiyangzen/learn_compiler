# Research: sources/llvm-project/llvm/include/llvm/Support/AMDGPUObjLinkingInfo.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/AMDGPUObjLinkingInfo.h`
Purpose: shared enums for `.amdgpu.info` object-linking metadata between LLVM AMDGPU backend and LLD.

Important symbols/configuration: `InfoKind` enumerates entry kinds with a compact binary layout contract `[kind:u8][len:u8][payload]`; entries after `INFO_FUNC` belong to that function scope. `FuncInfoFlags` is a bitmask enum with `FUNC_USES_VCC`, `FUNC_USES_FLAT_SCRATCH`, `FUNC_HAS_DYN_STACK`.

Dependencies: `BitmaskEnum.h`, `<cstdint>`.

Integration role: cross-component ABI contract for linker-visible function/resource/call graph metadata.

Risks: comments explicitly make unknown kinds forward-compatible by length-skipping, so kind numbers are format-stable. Any change here requires coordinated backend and linker updates.

Study notes: this is small but high-stakes: it defines an on-disk section protocol, not just an internal enum.
