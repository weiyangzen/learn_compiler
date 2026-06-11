# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/MachO.h

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/MachO.h`
Purpose: master Mach-O format header for LLVM. It defines constants, enums, on-disk structs, relocation kinds, CPU/platform registries, dyld chained-fixup structures, code-signing metadata, and byte-swap helpers.

Important symbols/configuration: magic constants, `LoadCommandType` generated from `MachO.def`, `SectionType`, relocation enums for generic/PPC/ARM/ARM64/RISCV/x86_64, many Mach-O structs (`mach_header[_64]`, `segment_command[_64]`, `section[_64]`, `nlist[_64]`, `relocation_info`, `dyld_*`), `swapStruct(...)` overloads, `getCPUType`/`getCPUSubType`, and the packed `macho_load_command` union generated from `MachO.def`.

Dependencies: `Compiler.h`, `DataTypes.h`, `Error.h`, `SwapByteOrder.h`, forward-declared `Triple`, and the macro table in `MachO.def`.

Integration role: foundational ABI definition layer for Mach-O object parsing/emission. The many `swapStruct` overloads make it the central endian-normalization surface too.

Risks: this file is layout-sensitive and very broad; any struct change can silently break binary parsing. It also mixes multiple concerns: core file format, thread states, dyld fixups, and code-signing metadata, which increases maintenance complexity.

Study notes: `MachO.def` drives several generated pieces here. The other structural theme is “raw struct plus `swapStruct`,” which is LLVM’s recurring strategy for Mach-O byte order handling.
