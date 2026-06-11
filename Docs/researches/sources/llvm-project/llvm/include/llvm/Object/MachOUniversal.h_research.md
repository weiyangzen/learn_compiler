# Research: sources/llvm-project/llvm/include/llvm/Object/MachOUniversal.h

Source group: `group-006225-a593dc9a1d0b`
Grouped report: `Docs/researches/groups/group-006225-a593dc9a1d0b_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/MachOUniversal.h`
- Purpose: models Mach-O fat/universal binaries as a `Binary` containing multiple architecture slices.
- Important symbols: `MachOUniversalBinary`, nested `ObjectForArch`, `object_iterator`, `MaxSectionAlignment`, and slice materializers `getAsObjectFile`, `getAsIRObject`, `getAsArchive`.
- Dependencies/integration: depends on Mach-O fat headers from `BinaryFormat/MachO.h`, reuses `MachOObjectFile::getArchTriple`, and bridges one container format to several payload kinds (`MachOObjectFile`, `IRObjectFile`, `Archive`).
- Risks/study notes: 32-bit vs 64-bit fat-header handling is split in accessors; offset/size/alignment correctness is critical because this layer is the trust boundary before constructing child binaries.
