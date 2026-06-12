# Research: sources/linux/arch/arm64/kernel/io.c

## Purpose
Implements efficient aligned bulk copies from normal memory into MMIO space for 32-bit and 64-bit element sizes.

## Important APIs/Data Structures
Exports `__iowrite64_copy_full()` and `__iowrite32_copy_full()`. The main internal mechanism is the `memcpy_toio_aligned(...)` macro, which batches stores in groups that are friendly to write-combining windows.

## Control Flow
Each exported helper expands the alignment-aware macro for its element width, performing grouped fixed-size stores down to 8/4/2/1 elements and then issuing `dgh()` to order device writes appropriately.

## Dependencies
Depends on generic I/O type definitions, the architecture-provided `__const_memcpy_toio_aligned*` helpers/macros, and the arm64 `dgh` ordering primitive.

## Integration Points
Used by higher-level I/O code that wants a fast path for copying linear buffers into device apertures without open-coding MMIO loops.

## Risks
These helpers assume the caller has already chosen a matching aligned path. Misuse on unaligned addresses or wrong element counts would violate the assumptions behind the specialized copy sequence.

## Test/Build Signals
Build signals are the exported symbols only; there are no runtime diagnostics or self-tests in this file.
