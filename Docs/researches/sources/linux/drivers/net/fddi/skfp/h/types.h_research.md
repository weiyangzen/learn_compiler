# Research: sources/linux/drivers/net/fddi/skfp/h/types.h

## Purpose

`types.h` is a small portability shim for the SKFP driver. It imports Linux integer types, neutralizes legacy packing and far-pointer annotations, and maps the driver's old port I/O helper names to Linux MMIO accessors.

## Important APIs/Data Structures

This file declares no data structures. Its important definitions are:

- `_packed`, currently empty.
- `far` and `_far`, currently empty, preserving old DOS/OS2/AIX-era pointer syntax in shared driver code.
- `inp(p)`, `inpw(p)`, and `inpd(p)` mapped to `ioread8`, `ioread16`, and `ioread32`.
- `outp(p,c)`, `outpw(p,s)`, and `outpd(p,l)` mapped to `iowrite8`, `iowrite16`, and `iowrite32`.

## Control Flow

The file has no direct control flow. It affects all driver paths that use legacy I/O helper names:

- `hwt.c` starts, stops, and reads the hardware timer with `outpd`, `outpw`, and `inpd`.
- `hwmtm.c` initializes descriptor rings, dispatches interrupts, starts BMUs, and clears IRQ bits with `inpw`, `outpw`, and `outpd`.
- `pcmplc.c` reads and writes PLC registers with `inpw` and `outpw`.

## Dependencies

The file includes `<linux/types.h>` and assumes the Linux I/O accessors are available through included OS headers. In this tree, `targetos.h` includes `<asm/io.h>`, but many `.c` files include `types.h` before other headers, so the build depends on broader include order supplying declarations for `ioread*` and `iowrite*`.

## Integration Points

The integration point is source compatibility. Legacy SKFP code uses `inp`, `inpw`, `inpd`, `outp`, `outpw`, and `outpd` throughout hardware-facing paths. This header lets that code compile against Linux MMIO semantics without renaming every call site.

It also preserves source compatibility for declarations that still use `char far *` or `_packed` annotations, notably in `hwmtm.c` transmit and receive fragment interfaces.

## Risks

The accessors use Linux `ioread*` and `iowrite*`, which are intended for `__iomem` addresses. Passing non-I/O memory to these macros is invalid. Conversely, for true port-I/O hardware, the active address mapping must still produce an acceptable cookie for these functions.

Because `_packed` is empty, any structure that still relies on exact packed layout would not be packed by this header. In the listed files, descriptor structures are provided elsewhere and use explicit hardware-oriented fields, but this remains a portability risk.

The helper macros do not enforce endianness; callers still need `cpu_to_le32`, `le32_to_cpu`, or hardware-specific byte ordering where appropriate.

## Test/Build Signals

Build signals include successful compilation without implicit declarations for `ioread*` or `iowrite*`. Sparse checks should reveal incorrect `__iomem` usage if enabled.

Runtime signals are basic but important: register reads and writes must produce correct adapter behavior, including timer start/stop, descriptor DMA start, interrupt acknowledgement, and PLC state transitions.
