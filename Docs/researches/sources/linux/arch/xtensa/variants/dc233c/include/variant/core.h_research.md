# Research: sources/linux/arch/xtensa/variants/dc233c/include/variant/core.h

## Purpose
This header is the generated core description for the `dc233c` Xtensa variant. It fixes the ISA, cache, interrupt, vector, and MMU parameters for a Linux build targeting that exact Diamond configuration.

## Important APIs/Data Structures
- ISA macros describe a little-endian, windowed LX4.0.1-class core with `THREADPTR`, external registers, coprocessor support, MAC16, and no boolean registers or HiFi package.
- Cache macros describe 16 KiB instruction and data caches with 32-byte lines, writeback D-cache, and instruction/data access size fields in the privileged section.
- Interrupt definitions provide 22 interrupts, 3 timers, high-priority interrupts, NMI, and interrupt-level masks.
- Vector macros place reset at `0xFE000000`/`0x00001000` and exception vectors in the `0x00002000`-`0x000023C0` range.
- MMU metadata exposes autorefill TLB geometry via `XCHAL_ITLB_ARF_ENTRIES_LOG2` and `XCHAL_DTLB_ARF_ENTRIES_LOG2`.

## Control Flow
The file has no runtime execution path. Instead, its macros drive compilation decisions in Xtensa arch code: which features exist, how exception vectors are addressed, and how caches and TLBs should be managed.

## Dependencies
It is included through the Xtensa core-config wrapper and consumed by assembly entry code, MMU code, cache code, and IRQ code. It also needs to match the `dc233c` `tie.h` and `tie-asm.h` descriptions of extra register state.

## Integration Points
The vector layout and interrupt count integrate directly with Linux exception stubs. `THREADPTR`, MAC16, and coprocessor feature bits influence context-save logic, while cache and MMU constants shape low-level memory-management code.

## Risks
Generated constants are brittle: if they drift from the real target core, failures will appear in early boot or under interrupts rather than at compile time. This header is also close to the `csp`/`test_kc705` style, so confusing variants with superficially similar vector layouts is possible.

## Test/Build Signals
Build signals include successful assembly of vector code and MMU/cache code using these constants. Runtime signals include booting via the advertised reset vectors, correct interrupt routing, and working cache/TLB behavior on `dc233c`.
