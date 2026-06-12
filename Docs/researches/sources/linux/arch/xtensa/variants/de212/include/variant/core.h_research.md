# Research: sources/linux/arch/xtensa/variants/de212/include/variant/core.h

## Purpose
This file is the generated core-configuration header for the `de212` Xtensa variant. It defines the processor feature set that the Linux Xtensa port must honor for this specific core build.

## Important APIs/Data Structures
- ISA macros describe a little-endian, windowed LX6.0.2-class core with MAC16 and external registers, but notably without `THREADPTR`, boolean registers, or any coprocessor support.
- Cache macros describe 8 KiB instruction and data caches, 32-byte lines, writeback D-cache, and no dynamic ways.
- Interrupt definitions provide 22 interrupts, 3 timers, high-priority interrupts, and NMI support.
- Vector macros place reset at `0x50000000`/`0x40000400` and regular exception vectors in the `0x60000000` region.
- MMU macros expose the TLB/autorefill parameters used by low-level memory-management code.

## Control Flow
The header is not executable; its control flow is entirely compile-time. Xtensa code uses the feature bits to include or exclude register-save code, place vectors, and size cache/MMU structures.

## Dependencies
It is consumed through the normal Xtensa config include chain and must match the paired `de212` `tie.h` and `tie-asm.h` files. Exception entry, cache handling, IRQ code, and MMU code all depend on it.

## Integration Points
This variant differs materially from `csp`/`dc233c` because it disables `THREADPTR` and all coprocessors. That changes how thread-local state, coprocessor management, and save-area generation integrate with the rest of the Xtensa port.

## Risks
Code shared across Xtensa variants may accidentally assume `THREADPTR` or coprocessor support exists, which would be wrong here. The unusual reset/vector bases (`0x50000000` and `0x60000000`) also make address-map mismatches particularly dangerous during boot.

## Test/Build Signals
Build signals include correct compilation of arch code with `XCHAL_HAVE_THREADPTR == 0` and `XCHAL_HAVE_CP == 0`. Runtime signals are successful boot through the configured vectors and stable interrupt/MMU behavior on a `de212` target.
