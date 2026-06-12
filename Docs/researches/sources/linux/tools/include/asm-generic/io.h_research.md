# Research: sources/linux/tools/include/asm-generic/io.h

## Purpose
Provides generic memory-mapped I/O accessors for tools builds when no architecture-specific `asm/io.h` is selected.

## Important APIs/data structures
Raw accessors `__raw_readb/w/l/q` and `__raw_writeb/w/l/q`, ordered accessors `readb/w/l/q` and `writeb/w/l/q`, relaxed variants, stream helpers `readsb/sw/sl/sq` and `writesb/sw/sl/sq`, and MMIO logging stubs.

## Control flow
Read helpers log, issue a pre-read barrier, read native or little-endian data, issue a post-read barrier, log again, and return. Write helpers log, issue write barriers, store the value, mark pending write ordering, and log completion. Bulk helpers loop over element counts.

## Dependencies
Includes `asm/barrier.h`, `asm/byteorder.h`, `linux/compiler.h`, `linux/kernel.h`, and `linux/types.h`; relies on endian conversion macros and `__iomem` annotations.

## Integration points
Selected by `asm/io.h` for non-x86 tools builds and re-exported by `linux/io.h`.

## Risks
The generic implementation assumes direct volatile memory access is valid for the target. Ordering hooks are weak fallbacks unless the architecture supplies stronger barriers.

## Test/build signals
Compile drivers or tools using MMIO helpers on fallback architectures; hardware behavior must be validated by integration tests because this header alone cannot emulate device ordering.
