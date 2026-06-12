# Research: sources/linux/arch/sparc/kernel/auxio_32.c

## Purpose
Implements AUXIO register discovery and control for 32-bit SPARC systems, plus optional sun4m power-control register probing.

## Important APIs/Data Structures
- Global `auxio_register` is intentionally non-static because assembly references it.
- `auxio_probe()` searches PROM nodes, maps the AUXIO register, and initializes the LED bit.
- `get_auxio()` and `set_auxio()` provide exported byte-level access to the register.
- `auxio_power_probe()` maps a separate power-control register if present.

## Control Flow
Early boot scans PROM siblings for `auxiliary-io` or fallback `obio/auxio`, maps the register, adjusts alignment on sun4m hardware, and enables a known LED state. Runtime callers can then read or atomically update AUXIO bits through a spinlock-protected RMW path. A separate probe searches for a `power` node under `obio` and maps it for power-off support.

## Dependencies
Depends on PROM APIs, OF ioremap, SBUS accessors, SPARC CPU model detection, and exported AUXIO constants.

## Integration Points
Used by platform code, floppy-related assembly, and device-scan boot flow (`devices.c`) to establish basic board control on 32-bit systems.

## Risks
Platform-specific branching is critical. Some machines intentionally have no AUXIO, others must halt if expected hardware is missing, and only certain CPU models permit writes. Misprogramming AUXIO bits can affect LEDs or power control.

## Test/Build Signals
Build signal is selection of `auxio_32.o` via `auxio_$(BITS).o`. Runtime signals are successful PROM discovery, register mapping, and exported AUXIO operations.
