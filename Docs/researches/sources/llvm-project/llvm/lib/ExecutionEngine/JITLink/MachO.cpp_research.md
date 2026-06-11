# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/MachO.cpp

Source group: `group-006332-235fce3fb8b3`
Grouped report: `Docs/researches/groups/group-006332-235fce3fb8b3_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/MachO.cpp`
- Purpose: top-level Mach-O object parsing/dispatch plus utility for synthesizing a local Mach-O header block inside a `LinkGraph`.
- Important symbols/config: `createLinkGraphFromMachOObject` switches on Mach-O magic and CPU type, only accepting 64-bit arm64/x86_64; `link_MachO` dispatches by target arch; `getOrCreateLocalMachOHeader` creates a `__TEXT,__lcl_macho_hdr` section containing a synthetic `mach_header_64`.
- Dependencies: Mach-O format constants/helpers, `MachO_arm64.h`, `MachO_x86_64.h`, generic `LinkGraph`.
- Integration role: peer to the ELF top-level dispatch in `JITLink.cpp`, but also provides a reusable helper for Mach-O backends that need a local header symbol in the graph.
- Risks: 32-bit Mach-O is outright unsupported; unsupported CPU types return generic errors; header synthesis currently only handles `aarch64` and `x86_64`.
- Study notes: unlike the ELF files above, this file is mostly dispatch/glue. The local-header creation path is the one implementation detail worth remembering because it mutates section ordinals to force the header first in layout.
