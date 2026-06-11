# Research: sources/llvm-project/llvm/include/llvm/DWARFLinker/Classic/DWARFLinker.h

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DWARFLinker/Classic/DWARFLinker.h`
Purpose: classic monolithic DWARF linker API and core algorithm driver.

Key symbols/config: defines `DwarfEmitter` output interface, `DWARFLinker` implementation, worklist machinery (`WorklistItemType`, `WorklistItem`), linker options, ODR/clang-module handling, DIE discovery/cloning, accelerator emission, range/location/frame patching, and per-object `LinkContext`. Dependencies/integration: sits between `DWARFFile`/`AddressesMap` inputs and a `DwarfEmitter` such as `DwarfStreamer`; heavily depends on `CompileUnit`, `DeclContextTree`, DIE/line/range/location DWARF APIs. Risks/study notes: this header exposes the full pipeline shape; especially important are two-phase keep-analysis vs clone/emit, inter-CU reference handling, and ODR canonicalization via artificial type ownership.
