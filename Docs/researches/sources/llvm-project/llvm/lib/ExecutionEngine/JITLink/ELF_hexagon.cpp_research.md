# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_hexagon.cpp

Source group: `group-006332-235fce3fb8b3`
Grouped report: `Docs/researches/groups/group-006332-235fce3fb8b3_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_hexagon.cpp`
- Purpose: Hexagon ELF backend with straightforward RELA relocation translation and minimal default pass pipeline.
- Important symbols/config: `ELFLinkGraphBuilder_hexagon::getRelocationKind` maps supported `R_HEX_*` relocations to `hexagon::EdgeKind_hexagon`; `ELFJITLinker_hexagon::applyFixup` delegates entirely to `hexagon::applyFixup`.
- Dependencies: `hexagon.h`, generic ELF graph builder, generic linker utilities, `ObjectFile::createELFObjectFile`.
- Integration role: `createLinkGraphFromELFObject_hexagon` accepts only `Triple::hexagon`/`ELF32LE`; `link_ELF_hexagon` currently just adds mark-live, then links.
- Risks: explicitly rejects `SHT_REL`; PLT/GD_PLT relocations are currently collapsed to plain branch edges with TODO comments noting that real GOT/PLT and TLS `__tls_get_addr` handling is absent; no EH-frame or external-call table building yet.
- Study notes: this is the leanest backend here. The important takeaway is which Hexagon relocations are already modeled and which linker-generated structures are deferred.
