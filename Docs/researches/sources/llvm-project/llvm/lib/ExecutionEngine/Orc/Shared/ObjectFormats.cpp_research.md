# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Shared/ObjectFormats.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Shared/ObjectFormats.cpp`
Purpose: shared object-format metadata for ELF/COFF/Mach-O initializer/finalizer detection. Important globals are section-name constants and classifier helpers `isMachOInitializerSection(QualifiedName)`, `isELFInitializerSection`, `isELFFinalizerSection`, and `isCOFFInitializerSection`. Dependencies include `MachOInitSectionNames` from the Mach-O shared file and `llvm::is_contained`. Study note: ELF matching intentionally accepts suffix variants like `.init_array.foo` by consuming the prefix then permitting empty or `.` remainder.
