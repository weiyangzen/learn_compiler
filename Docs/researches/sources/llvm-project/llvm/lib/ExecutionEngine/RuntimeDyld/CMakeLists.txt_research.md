# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/CMakeLists.txt

Source group: `group-006338-be06e308a925`
Grouped report: `Docs/researches/groups/group-006338-be06e308a925_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/CMakeLists.txt`
Purpose: declares the `LLVMRuntimeDyld` component library and its compilation units.

Important symbols/configuration:
- Sources include core loader pieces: `RuntimeDyld.cpp`, format backends (`COFF`, `ELF`, `MachO`), memory manager, checker, symbol utilities, and MIPS target specialization.
- `DEPENDS intrinsics_gen` indicates generated intrinsics are required at build time.
- `LINK_COMPONENTS` ties this library to `Core`, `MC`, `Object`, `Support`, and `TargetParser`.

Dependencies/integration:
- This is the build-level aggregation point for the RuntimeDyld subsystem.
- Confirms RuntimeDyld is layered on LLVM object parsing and MC infrastructure rather than being standalone.

Risks:
- Target coverage is explicit here; adding backend code without updating this list would silently exclude it from the library.
- Only `Targets/RuntimeDyldELFMips.cpp` is listed from `Targets/`, so other target-specific support seen elsewhere must come from additional translation units outside this manifest or headers.

Study notes:
- Useful map of the subsystem’s major implementation files and compile-time dependencies.
