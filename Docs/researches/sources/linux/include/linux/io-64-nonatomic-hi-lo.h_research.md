# Research: sources/linux/include/linux/io-64-nonatomic-hi-lo.h

## Purpose
This header supplies fallback 64-bit MMIO accessors for hardware that requires non-atomic 32-bit high-word then low-word ordering. It fills in `readq`, `writeq`, relaxed variants, and `ioread64`/`iowrite64`-style APIs when architecture headers have not provided them.

## Important APIs/Data Structures
The core helpers are `hi_lo_readq()`, `hi_lo_writeq()`, `hi_lo_readq_relaxed()`, and `hi_lo_writeq_relaxed()`. I/O accessor variants include `ioread64_hi_lo()`, `iowrite64_hi_lo()`, `ioread64be_hi_lo()`, and `iowrite64be_hi_lo()`. The header conditionally defines `readq`, `writeq`, `readq_relaxed`, `writeq_relaxed`, `ioread64`, `iowrite64`, `ioread64be`, and `iowrite64be` and marks non-atomic aliases with `*_is_nonatomic`.

## Control Flow
Reads load the high 32 bits first and then the low 32 bits, recombining them as `low + ((u64)high << 32)`. Writes split a 64-bit value and write the high 32 bits before the low 32 bits. Big-endian `ioread64be`/`iowrite64be` use `ioread32be()`/`iowrite32be()` with ordering adjusted to preserve high-low semantics.

## Dependencies
The header includes `linux/io.h` for MMIO accessors and `asm-generic/int-ll64.h` for integer types. With `CONFIG_GENERIC_IOMAP && CONFIG_64BIT`, public `ioread64*` names resolve to `__ioread64*_hi_lo`; otherwise they resolve directly to inline helpers.

## Integration Points
Drivers include this header when a device register pair must be accessed high word first and native atomic 64-bit MMIO is unavailable or inappropriate. It integrates with generic MMIO helpers while preserving the device-specific ordering requirement.

## Risks
These operations are explicitly non-atomic; hardware must tolerate split 32-bit accesses. Including the wrong hi-lo/lo-hi header can corrupt device register semantics. Pointer arithmetic is performed on `__iomem` addresses, so callers must pass correctly mapped and aligned register bases.

## Test/Build Signals
Builds should verify no conflicting architecture `readq` or `ioread64` definitions are present. Hardware or emulated register tests should confirm high-before-low ordering for reads and writes, including relaxed and big-endian variants.
