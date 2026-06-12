# Research: sources/linux/drivers/ata/pata_gayle.c

## Purpose
`pata_gayle.c` is a libata platform driver for the Amiga Gayle IDE controller. It exposes one PIO-only port, supports two slightly different platform styles (A1200 explicit interrupt acknowledge versus A4000 style), and maps the controller's custom register layout into libata's SFF interface.

## Important APIs and data structures
- `pata_gayle_data_xfer()` performs raw 16-bit PIO transfers with odd-byte cleanup.
- `pata_gayle_set_mode()` forces all enabled devices into libata PIO mode without attempting retiming.
- `pata_gayle_irq_check()` reads a platform-provided IRQ-status port.
- `pata_gayle_irq_clear()` acknowledges interrupts by reading status and writing `0x7c` to the IRQ port.
- `pata_gayle_init_one()` consumes `struct gayle_ide_platform_data`, selects A1200 or A4000 ops, and fills ATA register windows.

## Control flow
1. Probe fetches platform data, requests the shared memory region, allocates a one-port host, and selects the ops table based on `explicit_ack`.
2. It sets the ATA register map using the Amiga Zorro address space, stores the IRQ-status port in `private_data`, and marks the port as `ATA_FLAG_NO_IORDY`.
3. `ata_host_activate()` attaches shared Amiga IRQ handling through `ata_sff_interrupt()`.
4. Runtime data movement uses custom PIO transfer helpers, while device mode is fixed by `pata_gayle_set_mode()`.
5. Remove detaches the host cleanly.

## Dependencies
The source depends on Amiga-specific platform data and interrupt definitions, raw 16-bit I/O helpers, and libata SFF core. There is no DMA path or PM support.

## Integration points
It integrates with libata through custom SFF data-transfer and optional IRQ-ack hooks, and with platform code through `gayle_ide_platform_data` for base address and IRQ-port selection.

## Risks
The driver assumes hardware timing is already acceptable and never attempts active retuning. Correct interrupt behavior depends on platform data and the explicit-ack flag being accurate. Since all transfers are software PIO, performance is limited and CPU-intensive.

## Test/build signals
Build signals are minimal and rely on platform registration plus module aliasing. There are no tests. Useful runtime checks are A1200 versus A4000 interrupt behavior, register-window mapping, and stable PIO operation for master/slave devices.
