# Research: sources/linux/drivers/misc/altera-stapl/altera-lpt.c

## Purpose
Provides an optional default JTAG bit-banging backend using a PC parallel port ByteBlaster-style interface.

## Important APIs/Data Structures
The public function is `netup_jtag_io_lpt(void *device, int tms, int tdi, int read_tdo)`. Local helpers `byteblaster_write()` and `byteblaster_read()` access I/O ports using `outb()` and `inb()`. `lpt_hardware_initialized` tracks one-time control-register setup.

## Control Flow
On first use, the control register is initialized. Each call maps TDI and TMS into output bits, optionally samples TDO from the status register, toggles TCK high, then returns TCK low. The `device` argument is unused.

## Dependencies
Depends on `CONFIG_HAS_IOPORT` via the Makefile, `linux/io.h`, and the declaration in `altera-exprt.h`.

## Integration Points
`altera_init()` assigns this function as the default `jtag_io` callback when a caller did not supply one and I/O ports are available. JTAG scan helpers then call it for every bit transition.

## Risks
Uses hard-coded base offset `0x378` plus register offsets and assumes legacy parallel-port hardware. It has global initialization state, no locking, and no per-device addressing despite the callback signature.

## Test/Build Signals
Build signal is inclusion only when `CONFIG_HAS_IOPORT` is set. Runtime validation requires hardware or an I/O-port test harness capable of checking TMS/TDI/TCK toggling and inverted TDO interpretation.
