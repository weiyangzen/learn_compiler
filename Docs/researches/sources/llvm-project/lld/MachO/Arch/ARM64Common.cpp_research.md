# Research: sources/llvm-project/lld/MachO/Arch/ARM64Common.cpp

## Purpose
Provides shared ARM64 and ARM64_32 relocation behavior. It extracts embedded addends, applies ARM64 relocation fixups, relaxes GOT loads, handles DTrace probe rewrites, and reports unaligned page-offset load/store relocations.

## Important APIs and Data Structures
Key methods are `ARM64Common::getEmbeddedAddend()`, `relocateOne()`, `relaxGotLoad()`, and `handleDtraceReloc()`. The local `writeValue()` writes 32-bit or 64-bit unsigned/subtractor relocation values. The two public `reportUnalignedLdrStr()` overloads convert either a `Relocation` or `SymbolDiagnostic` into a location-aware diagnostic.

## Control Flow
`getEmbeddedAddend()` reads section contents only for UNSIGNED and SUBTRACTOR relocations; instruction relocations use paired ADDEND relocations and return zero here. `relocateOne()` switches on the Mach-O relocation type, then either writes an absolute value, applies PC-relative GOT pointer adjustment, or encodes branch/page/pageoff immediates through inline helpers. `relaxGotLoad()` validates an LDR immediate instruction and rewrites it to ADD immediate. DTrace handling turns probe calls into NOPs and isenabled calls into a zero-return sequence outside relocatable output.

## Dependencies
Depends on `ARM64Common.h` for encoding helpers, `ErrorHandler` for diagnostics, endian utilities, Mach-O relocation constants, and global input-buffer state for source locations.

## Integration Points
ARM64 and ARM64_32 target classes inherit this behavior. Relocation application is called by input-section writing and thunk/stub materialization paths. GOT-load relaxation is used when the linker can convert a GOT load to direct address materialization. DTrace rewrites integrate with relocation handling for special probe symbols.

## Risks
Instruction relocation addends are intentionally not extracted here, so malformed embedded immediates may be missed until later checks. Pageoff encoding depends on alignment diagnostics from `ARM64Common.h`. `relaxGotLoad()` only checks the instruction mask; new instruction forms need explicit support. DTrace symbol matching is prefix based.

## Test and Build Signals
Build coverage comes from `Arch/ARM64Common.cpp` in `lldMachO`. Runtime signals include relocation overflow tests, GOT-load relaxation tests, DTrace tests, unaligned LDR/STR diagnostics, and ARM64_32 reuse of the common path.
