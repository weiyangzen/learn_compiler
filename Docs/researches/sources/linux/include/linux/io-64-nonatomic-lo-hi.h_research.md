# Research: sources/linux/include/linux/io-64-nonatomic-lo-hi.h

## Purpose
This header provides fallback 64-bit MMIO helpers for devices that require non-atomic low-word then high-word 32-bit accesses. It supplies default `readq`/`writeq`, relaxed variants, and `ioread64`/`iowrite64` aliases when not already defined.

## Important APIs/Data Structures
Key helpers are `lo_hi_readq()`, `lo_hi_writeq()`, `lo_hi_readq_relaxed()`, `lo_hi_writeq_relaxed()`, `ioread64_lo_hi()`, `iowrite64_lo_hi()`, `ioread64be_lo_hi()`, and `iowrite64be_lo_hi()`. Conditional macros install these as `readq`, `writeq`, `readq_relaxed`, `writeq_relaxed`, `ioread64`, `iowrite64`, `ioread64be`, and `iowrite64be`, with `*_is_nonatomic` markers.

## Control Flow
Little-endian reads load the low 32-bit register first and the high 32-bit register second, then combine them into a 64-bit value. Writes emit the low 32 bits first, followed by the high 32 bits. Big-endian accessor variants use the corresponding `ioread32be()` and `iowrite32be()` operations and address offsets that preserve low-high transaction order.

## Dependencies
The header includes `linux/io.h` and `asm-generic/int-ll64.h`. The public `ioread64*` macro target changes when `CONFIG_GENERIC_IOMAP` and `CONFIG_64BIT` are both set, matching generic iomap naming conventions.

## Integration Points
Drivers use this header for MMIO register pairs documented as low-high access order. It provides a common fallback across architectures that do not offer atomic 64-bit MMIO primitives.

## Risks
Using this header for a high-low device, or vice versa, can acknowledge, latch, or update registers in the wrong order. The helpers do not make the two 32-bit transfers atomic. Relaxed variants also weaken ordering relative to normal MMIO accessors.

## Test/Build Signals
Compile tests should cover architectures with and without existing `readq`/`writeq` definitions. Device tests should observe bus transactions or register side effects to confirm low-before-high ordering for normal, relaxed, and big-endian helpers.
