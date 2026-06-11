# Research: sources/llvm-project/llvm/lib/BinaryFormat/CMakeLists.txt

Source group: `group-006264-23e55c3ce52b`
Grouped report: `Docs/researches/groups/group-006264-23e55c3ce52b_research.md`

## `sources/llvm-project/llvm/lib/BinaryFormat/CMakeLists.txt`
- Purpose: declares the `LLVMBinaryFormat` component library and its compilation units.
- Important configuration: source list includes format helpers for COFF, ELF, Mach-O, Wasm, XCOFF, MsgPack, DXContainer, SFrame, and AMDGPU metadata; `ADDITIONAL_HEADER_DIRS` points at `llvm/BinaryFormat`; `LINK_COMPONENTS` are `Support` and `TargetParser`.
- Dependencies: build-time aggregation point for all files in this subset.
- Integration role: determines what code lands in the `LLVMBinaryFormat` library and what LLVM components it may depend on.
- Risks: missing a new source here silently excludes functionality from the library; link component list constrains allowable dependencies.
- Study notes: this file is the quickest map of the BinaryFormat subsystem surface.
