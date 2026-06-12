# Research: sources/linux/arch/sparc/kernel/of_device_common.h

## Purpose
This header defines the shared bus-translation interface for SPARC Open Firmware device scanning. It gives the 32-bit and 64-bit OF device walkers a common way to read multi-cell addresses and describe bus-specific translation behavior.

## Important APIs and Data Structures
- `of_read_addr(const u32 *cell, int size)` assembles a big-endian cell array into a `u64`.
- `OF_MAX_ADDR_CELLS` caps temporary address-cell storage at four cells.
- `struct of_bus` packages a bus translator's name, property name, match predicate, cell-count function, address mapper, and flag mapper.
- Forward declarations for the default and SBUS helpers implemented in `of_device_common.c`.

## Control Flow
This file contains no runtime control flow beyond `of_read_addr()`, which iteratively shifts and combines 32-bit cells. The main design role is to let arch-specific scanners build arrays of `struct of_bus` entries with uniform callbacks.

## Dependencies
- Requires OF `device_node` and Linux resource semantics in the translation callbacks, though it does not include those headers itself here.
- Implementations of the declared helpers live in `of_device_common.c`.

## Integration Points
- Included directly by both `of_device_32.c` and `of_device_64.c`.
- Acts as the contract between shared translation helpers and architecture-specific bus tables.

## Risks
- `of_read_addr()` truncates to 64 bits by design, so wider address encodings would not be representable here.
- `OF_MAX_ADDR_CELLS` constrains temporary translation storage and must stay aligned with the assumptions in the scanner code.

## Test/Build Signals
- Header-only infrastructure; the signal is successful compilation of both OF scanning implementations against this callback contract.
