# Research: sources/linux/arch/m68k/emu/nfcon.c

## Purpose
This file implements an ARAnyM NatFeat console and tty driver. It forwards kernel console output and tty writes to the emulator's `NF_STDERR` feature.

## Important APIs/Data Structures
- `nfputs()`: chunked 64-byte NatFeat stderr writer.
- `nf_console`: `struct console` named `"nfcon"`.
- `nfcon_tty_ops`: tty operations that route writes and characters to NatFeat.
- `nfcon_tty_port` and `nfcon_tty_driver`: tty infrastructure objects.
- `nf_debug_setup()`: early boot parameter handler enabling `debug=nfcon`.
- `nfcon_init()` / `nfcon_exit()`: module init/exit for tty and console registration.

## Control Flow
At init, the driver looks up `NF_STDERR`, allocates a one-port tty driver, initializes the tty port, registers the tty driver, and registers `nf_console` if it was not already enabled by the early `debug=nfcon` path. Runtime writes from either the console layer or tty layer funnel through `nfputs()`, which copies chunks into a small physically contiguous stack buffer and calls the NatFeat stderr entry point.

## Dependencies
The file depends on the NatFeat core layer, console and tty subsystems, and physical-address conversion of temporary buffers.

## Integration Points
It integrates with early boot debugging through `early_param("debug", ...)`, with the Linux console layer as a regular console backend, and with userspace via the tty driver.

## Risks
Only transmit paths are implemented; there is no receive side. Buffer handling assumes the small stack buffer is safely physically addressable, which is appropriate here but important to the NatFeat ABI.

## Test/Build Signals
- Built when `CONFIG_NFCON` is enabled.
- Runtime signals include successful tty registration and visible kernel output in the emulator when `nfcon` is active.
- No direct tests exist.
