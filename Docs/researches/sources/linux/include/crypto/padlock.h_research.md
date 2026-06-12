# Research: sources/linux/include/crypto/padlock.h

## Purpose
This header provides constants for VIA PadLock hardware crypto drivers, including alignment, log prefix, and algorithm priorities.

## Important APIs and Data Structures
`PADLOCK_ALIGNMENT` and `STACK_ALIGN` define alignment requirements. `PADLOCK_CRA_PRIORITY` and `PADLOCK_COMPOSITE_PRIORITY` set crypto API selection priority. `PFX` standardizes driver log prefixes.

## Control Flow
PadLock driver code uses these constants when aligning stack/data buffers, registering algorithms, and emitting messages. The crypto API priority values influence provider selection when multiple implementations exist.

## Dependencies
The header relies on build context such as `KBUILD_MODNAME` and architecture-specific stack alignment configuration.

## Integration Points
PadLock AES/SHA and composite drivers include this header while registering hardware-accelerated crypto algorithms.

## Risks
Incorrect alignment can fault or degrade hardware instructions. Overly high priority could select PadLock in cases where fallback would be safer or more complete.

## Test and Build Signals
Signals include x86 PadLock driver builds, crypto self-tests passing on PadLock-capable hardware, fallback behavior on unsupported CPUs, and no alignment warnings or faults.
