# Research: sources/llvm-project/llvm/lib/ObjCopy/CMakeLists.txt

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/CMakeLists.txt`
- Purpose: builds `LLVMObjCopy` and groups source/header files for IDE organization.
- Important symbols/configuration: `add_llvm_component_library(LLVMObjCopy ...)`, `ADDITIONAL_HEADER_DIRS`, `DEPENDS intrinsics_gen`, `LINK_COMPONENTS BinaryFormat Object Support MC`.
- Dependencies/integration: enumerates all format-specific objcopy sources (COFF, ELF, MachO, wasm, XCOFF, DXContainer) into one component library.
- Risks/study notes: source groups are cosmetic; the real build linkage is the component library declaration. New source files must be added here to participate in the library.
