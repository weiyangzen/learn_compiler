# Research: sources/llvm-project/llvm/lib/MC/CMakeLists.txt

Source group: `group-006355-e139db909a4f`
Grouped report: `Docs/researches/groups/group-006355-e139db909a4f_research.md`

## `sources/llvm-project/llvm/lib/MC/CMakeLists.txt`
Purpose: defines the `LLVMMC` component and its major subdirectories.

Important symbols/configuration:
- Builds a large MC library from assembler/object-streamer/writer infrastructure plus DXContainer/ELF/GOFF/etc. backends.
- `LINK_COMPONENTS` are `BinaryFormat`, `DebugInfoDWARFLowLevel`, `Support`, `TargetParser`.
- `DEPENDS intrinsics_gen`.
- Adds `MCParser` and `MCDisassembler` subdirectories.

Dependencies:
- Central dependency hub for MC-layer object format support and assembler infrastructure.

Integration role:
- This file declares the compilation boundary for nearly all target-independent MC machinery.

Risks:
- Build composition is broad; object-format codepaths sit in the same component, so link-time or layering changes here affect many tools.

Study notes:
- Useful as an index of major MC implementation files and supported object/container formats.
