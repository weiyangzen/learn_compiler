# Research: sources/linux/drivers/net/arcnet/com90io.c

## Purpose
ARCnet COM90xx driver variant for cards whose packet buffers are accessed through I/O ports rather than shared memory. It probes a user-specified I/O base, optionally auto-detects IRQ, installs ARCnet hardware callbacks, and registers one netdev.

## Important APIs/data structures
Internal entry points include `com90io_probe()`, `com90io_found()`, `com90io_reset()`, `com90io_command()`, `com90io_status()`, `com90io_setmask()`, `com90io_copy_to_card()`, and `com90io_copy_from_card()`. Buffer helpers are `get_buffer_byte()`, `get_whole_buffer()`, and `put_whole_buffer()`. Module parameters are `io`, `irq`, and `device`; non-module boot setup uses `com90io=`.

## Control flow
Initialization allocates an ARCnet device, assigns requested base address and IRQ, maps IRQ 2 to 9, then calls `com90io_probe()`. Probe rejects missing base addresses, reserves the 16-port I/O window, checks for empty status, resets the card, validates status bits, clears reset/config flags, forces I/O-mapped 8-bit mode, verifies the signature byte, optionally probes IRQ using `probe_irq_on()/probe_irq_off()`, releases the temporary region, and calls `com90io_found()`. Found reserves IRQ and I/O region for runtime, installs `lp->hw` callbacks, sets config, reads station ID, and registers the netdev. Exit unregisters, clears I/O-map mode for compatibility with older drivers, frees IRQ and region, and frees the netdev.

## Dependencies
The file depends on kernel module parameters, I/O regions, IRQ probing, delays, netdevice registration, and ARCnet helpers from `arcdevice.h`. `com9026.h` supplies COM90xx register offsets. The actual packet path is delegated to the ARCnet core through `struct arcnet_local` hardware callbacks.

## Integration points
The integration contract is the `lp->hw` table populated in `com90io_found()`. ARCnet core uses it to command the card, read status, mask interrupts, reset, and move packet data through I/O-mapped buffers. Module init/exit bind this as a standalone single-device driver controlled by `io=`, `irq=`, and `device=`.

## Risks
No autoprobe exists for the base I/O address, so misconfiguration returns `-ENODEV` or can touch the wrong legacy I/O range if parameters are wrong. IRQ autoprobe depends on hardware interrupt behavior immediately after reset and can fail or be unsafe on some systems. Reset and config writes disturb the ARCnet token, and exit intentionally changes the card back toward memory-mapped mode for old-driver compatibility.

## Test/build signals
Build signals include `MODULE_DESCRIPTION("ARCnet COM90xx IO mapped chipset driver")`, `MODULE_LICENSE("GPL")`, `module_init(com90io_init)`, and `module_exit(com90io_exit)`. Runtime signals are successful I/O region reservation, valid status bits, signature byte `TESTvalue`, IRQ acquisition, and `register_netdev()` success. There are no in-file tests.
