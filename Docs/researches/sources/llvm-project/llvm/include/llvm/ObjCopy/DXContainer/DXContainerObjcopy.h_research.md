# Research: sources/llvm-project/llvm/include/llvm/ObjCopy/DXContainer/DXContainerObjcopy.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjCopy/DXContainer/DXContainerObjcopy.h`
Purpose: declares DXContainer objcopy backend entry point. Important symbols: `dxbc::executeObjcopyOnBinary(const CommonConfig&, const DXContainerConfig&, object::DXContainerObjectFile&, raw_ostream&)`. Dependencies: only forward declarations. Integration role: generic objcopy dispatch can route DXContainer binaries here. Risks/study notes: unlike some other backends, no `LLVM_ABI` annotation is present in this declaration.
