# Research: sources/llvm-project/llvm/lib/Object/MachOUniversal.cpp

Source group: `group-006368-358036b78c57`
Grouped report: `Docs/researches/groups/group-006368-358036b78c57_research.md`

## `sources/llvm-project/llvm/lib/Object/MachOUniversal.cpp`

Purpose: reader for Mach-O universal (“fat”) binaries. It parses the outer fat header and exposes each architecture slice as a Mach-O object, archive, or LLVM IR object.

Important symbols/configuration:
- `getUniversalBinaryStruct<T>` reads big-endian fat headers/arch records and byte-swaps on little-endian hosts.
- `MachOUniversalBinary::MachOUniversalBinary(...)` validates:
  - minimum file size
  - magic (`FAT_MAGIC` / `FAT_MAGIC_64`)
  - number of slices nonzero
  - arch table fits in file
  - each slice’s `offset + size` fits
  - alignment is within `MaxSectionAlignment`
  - slice offsets satisfy declared alignment
  - slices do not overlap headers or each other
  - no duplicate `(cputype, cpusubtype)` pairs
- `ObjectForArch` lazily decodes a single `fat_arch` / `fat_arch_64` entry and provides `getAsObjectFile`, `getAsIRObject`, and `getAsArchive`.

Dependencies/integration:
- Uses `MachOObjectFile`, `Archive`, and `IRObjectFile` factories to reinterpret a slice payload.
- Serves as the front door for multi-arch binaries in LLVM object handling; downstream tools can select a named architecture and then hand the inner slice to normal object/archive/IR code.

Risks:
- Validation is comprehensive for size/alignment/overlap, but slice payload type correctness is deferred until `getAsObjectFile`/`getAsArchive`/`getAsIRObject`.
- CPU subtype comparisons mask off `CPU_SUBTYPE_MASK`; that matches Mach-O conventions but is easy to miss when debugging arch-matching issues.

Study notes:
- The class is intentionally thin: it validates container structure, not inner slice semantics.
- The main conceptual split is outer big-endian universal header parsing here vs. inner Mach-O parsing in `MachOObjectFile.cpp`.
