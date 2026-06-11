# Research: sources/llvm-project/llvm/include/llvm/Object/MachOUniversalWriter.h

Source group: `group-006225-a593dc9a1d0b`
Grouped report: `Docs/researches/groups/group-006225-a593dc9a1d0b_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/MachOUniversalWriter.h`
- Purpose: declares writing support for universal/fat Mach-O binaries.
- Important symbols: `Slice` abstraction over one embedded binary, constructors for `MachOObjectFile`, `Archive`, and `IRObjectFile`, sort order via `operator<`, `FatHeaderType`, `writeUniversalBinary`, `writeUniversalBinaryToStream`.
- Dependencies/integration: uses Mach-O CPU/arch constants and LLVM binary classes; intended as the inverse of `MachOUniversalBinary`, with `Slice` carrying enough architecture/alignment metadata to lay out a correct fat file.
- Risks/study notes: alignment and slice ordering are ABI-relevant; note the explicit arm64-family ordering rule for `lipo` compatibility and the fact that pre-specified archive metadata can bypass inference.
