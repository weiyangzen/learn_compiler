# Research: sources/llvm-project/llvm/lib/ObjCopy/DXContainer/DXContainerObjcopy.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/DXContainer/DXContainerObjcopy.cpp`
- Purpose: implements DXContainer-specific objcopy operations such as dumping or extracting parts and removing sections.
- Important symbols: `extractPartAsObject`, `dumpPartToFile`, `handleArgs`, `executeObjcopyOnBinary`.
- Dependencies/integration: uses `DXContainerReader`, `DXContainerWriter`, `CommonConfig`, and the DXContainer object model.
- Risks/study notes: `DXIL` and `STAT` dumped parts skip a `ProgramHeader` prefix so the output becomes standalone bitcode-like payload. `OnlySection` overrides prior remove rules by rebuilding the predicate.
