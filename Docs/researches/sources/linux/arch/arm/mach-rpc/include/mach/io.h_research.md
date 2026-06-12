# Research: sources/linux/arch/arm/mach-rpc/include/mach/io.h

## Purpose
Defines the Acorn-specific `__io()` translation used to emulate PC-style port I/O over the platform’s MMIO-backed pseudo-ISA space.

## Important APIs/Data Structures
- `IO_SPACE_LIMIT` is fixed at `0xffff`.
- `__io(a)` maps a byte-style port address to `PCIO_BASE + (a << 2)`, reflecting the “low byte of each word” register layout.

## Control Flow
No runtime logic. Port-I/O callers use the macro to turn ISA-style offsets into the correct MMIO address.

## Dependencies
Depends on `mach/hardware.h` for `PCIO_BASE`.

## Integration Points
Supports floppy, parallel port, and compile-time serial assumptions that expect PC-style I/O semantics on RPC hardware.

## Risks
If the address transform changes, drivers using generic inb/outb-style paths will silently access the wrong MMIO locations.

## Test/Build Signals
Compile-time use is the main signal; runtime validation is correct behavior of devices that still rely on the pseudo-ISA I/O mapping.
