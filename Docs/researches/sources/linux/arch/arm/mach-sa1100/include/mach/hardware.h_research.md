# Research: sources/linux/arch/arm/mach-sa1100/include/mach/hardware.h

## Purpose
This header defines the SA1100 internal I/O virtual mapping scheme and the core `__REG`/`__PREG` access macros used by legacy platform code. It is the mandatory entry point for including `SA-1100.h`.

## Important APIs/Data Structures
The critical interfaces are `VIO_BASE`, `VIO_SHIFT`, `PIO_START`, `io_p2v()`, `io_v2p()`, `__MREG()`, `__REG()`, and `__PREG()`. `UNCACHEABLE_ADDR` is another low-level constant used by code that needs a known uncached location.

## Control Flow
There is no runtime flow; it defines address-translation macros that get compiled directly into pointer arithmetic. The include of `SA-1100.h` expands this into the full SA1100 register namespace.

## Dependencies
It depends on `IOMEM()` being available and on consumers respecting the "include `hardware.h`, not `SA-1100.h` directly" convention. `SA-1100.h` in turn depends on these macros to build register lvalues and physical-register addresses.

## Integration Points
Every mach-sa1100 driver in this subset integrates through this file, including SSP, suspend, early decompression UART output, and board-setup code. It is the shared contract for how physical SA1100 registers appear in kernel virtual space.

## Risks
The mapping logic is compact but easy to misuse, especially if a caller passes a virtual address where a physical address is expected. Because the interface is macro and pointer based, bugs often become silent MMIO corruption rather than obvious type errors.

## Test/Build Signals
Build success depends on all register macros expanding cleanly in both C and assembly. Runtime signals include any basic SA1100 peripheral access working at all, since the entire register model rests on this translation layer.
