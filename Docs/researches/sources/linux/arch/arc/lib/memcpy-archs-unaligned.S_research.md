# Research: sources/linux/arch/arc/lib/memcpy-archs-unaligned.S

## Purpose
Implements an ARCv2 `memcpy()` variant optimized for hardware that permits efficient unaligned memory access.

## Important APIs/Data Structures
- Exports `memcpy`.
- Macros `LOADX`/`STOREX` abstract 32-bit versus 64-bit load-store width depending on `CONFIG_ARC_HAS_LL64`.
- `ZOLSHFT` and `ZOLAND` parameterize chunk sizing for the zero-overhead loop.

## Control Flow
- Preserves the return pointer in `r3`.
- Copies bulk data in 32- or 64-byte groups using repeated `LOADX`/`STOREX`.
- Finishes any tail bytes with a simple bytewise loop.

## Dependencies
- Depends on ARCv2 unaligned-access capability and optional 64-bit load/store support.
- Chosen only when `CONFIG_ARC_USE_UNALIGNED_MEM_ACCESS` is enabled.

## Integration Points
- Selected by `arch/arc/lib/Makefile` as the ARCv2 `memcpy` for hardware/policy combinations that allow unaligned access.

## Risks
- Using this on hardware without reliable unaligned support would fault or corrupt data.
- The implementation is fast but assumes plain-copy semantics with no overlap handling.

## Test/Build Signals
- Runtime tests should emphasize odd source/destination alignments and large transfers.
- Build signal is selection under ARCv2 plus successful assembly with or without `CONFIG_ARC_HAS_LL64`.
