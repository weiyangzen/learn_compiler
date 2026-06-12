# Research: sources/linux/arch/arc/lib/memcpy-archs.S

## Purpose
Provides the ARCv2 `memcpy()` implementation for systems that should avoid direct unaligned word accesses, reconstructing aligned words from byte/halfword pieces when needed.

## Important APIs/Data Structures
- Exports `memcpy`.
- Macro families `SHIFT_*`, `MERGE_*`, and `EXTRACT_*` encode endian-aware word reconstruction.
- Supports both LL64 and 32-bit load/store widths through `LOADX`/`STOREX`.

## Control Flow
- Returns immediately on zero length and handles tiny copies bytewise.
- First aligns the destination byte-by-byte.
- If the source is aligned, bulk copy proceeds in large aligned chunks.
- Otherwise it branches into one of three reconstruction cases (`off by 1`, `off by 2`, `off by 3`) that combine adjacent aligned source words into correctly aligned destination words, then drains remaining bytes.

## Dependencies
- Depends on ARCv2 instruction set, endianness, and optional LL64 support.
- Selected when ARCv2 is built without `CONFIG_ARC_USE_UNALIGNED_MEM_ACCESS`.

## Integration Points
- Backing implementation for generic kernel `memcpy()` on ARCv2 systems that cannot or should not issue unaligned word accesses directly.

## Risks
- The three unaligned-source paths are subtle and endian-specific.
- Performance and correctness both depend on the destination-alignment prelude being exact.

## Test/Build Signals
- Runtime coverage should include every source misalignment class, aligned destination versus misaligned destination, and tail lengths across chunk boundaries.
- Build signal is ARCv2 assembly success in both endian modes.
