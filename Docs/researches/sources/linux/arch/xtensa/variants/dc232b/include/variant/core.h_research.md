# Research: sources/linux/arch/xtensa/variants/dc232b/include/variant/core.h

## Purpose
This file is the generated core-capability header for the `dc232b` Xtensa variant, identified as `Diamond 232L Standard Core Rev.B (LE)`. It gives the kernel a fixed description of ISA, cache, interrupt, vector, and MMU behavior for that processor build.

## Important APIs/Data Structures
- ISA macros describe a little-endian, windowed-register LX2.1.1-era core with `THREADPTR`, MAC16, coprocessor support, `S32C1I`, and absolute literals enabled, but no boolean register file.
- Cache macros describe 16 KiB I-cache and 16 KiB D-cache, 32-byte lines, four-way associativity, and writeback D-cache behavior.
- Interrupt metadata defines 22 interrupts, 3 timers, high-priority interrupts, NMI support, and interrupt-level masks.
- Exception-vector macros place reset at `0xFE000000` and `0xD8000500`, with normal vectors rooted in the `0xD0000000` region.
- MMU metadata includes autorefill TLB sizing via `XCHAL_ITLB_ARF_ENTRIES_LOG2` and `XCHAL_DTLB_ARF_ENTRIES_LOG2`.

## Control Flow
There is no executable control flow here; the file acts as a compile-time switchboard. Arch code reads these macros to choose endianness-sensitive code, size interrupt tables, place vectors, and enable only the hardware features this variant advertises.

## Dependencies
The header is consumed through the Xtensa core-config include chain and is expected to match the paired `dc232b` `tie.h` and `tie-asm.h` files. Low-level exception, cache, MMU, and IRQ code depend on its constants.

## Integration Points
Its vector addresses and interrupt counts directly affect Linux entry code. Its cache geometry influences cache-maintenance code, and its feature bits determine whether thread-pointer, coprocessor, and MAC16 handling is compiled in.

## Risks
This is an older generated format and exposes older naming/feature conventions. A mismatch between its vector/MMU values and the actual silicon or simulator configuration would break boot or exception handling. Absolute-literal support also changes code-generation assumptions.

## Test/Build Signals
Successful boot through the `dc232b` reset vector layout, correct interrupt delivery, and working TLB/cache behavior are the main runtime signals. Build-time confidence comes from successful assembly of arch code that references the advertised features and vector locations.
