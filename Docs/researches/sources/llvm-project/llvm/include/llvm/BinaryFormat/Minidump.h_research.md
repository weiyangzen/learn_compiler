# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/Minidump.h

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/Minidump.h`
Purpose: Windows minidump format constants and typed structures for headers, streams, memory maps, system info, modules, threads, and exceptions.

Important symbols/configuration: `Header`, `StreamType`, `LocationDescriptor`, memory descriptor/list structs, `MemoryProtection`/`MemoryState`/`MemoryType` bitmask enums, `SystemInfo`, `Module`, `Thread`, `Exception`, `ExceptionStream`, and the `DenseMapInfo<StreamType>` specialization. Most fields use `support::ulittle*` wrappers for explicit little-endian layout.

Dependencies: `BitmaskEnum.h`, `DenseMapInfo.h`, `Endian.h`, and generated constant tables from `MinidumpConstants.def`.

Integration role: shared ABI definition layer for minidump readers and analyzers. Endian-wrapped fields and `static_assert(sizeof(...))` checks make the binary layout contract explicit.

Risks: raw-struct comparison via `memcmp` in `VSFixedFileInfo::operator==` depends on stable object representation; overall correctness depends on never violating the documented packed sizes.

Study notes: the use of endian wrapper types is the main pattern here, contrasting with Mach-O’s swap-after-read model. The `DenseMapInfo` specialization shows these enums are intended for indexed lookup in analysis code.
