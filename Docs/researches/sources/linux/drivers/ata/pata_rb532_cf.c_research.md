# Research: sources/linux/drivers/ata/pata_rb532_cf.c
## Purpose
This driver binds the CompactFlash interface on MikroTik RouterBoard 532 hardware to libata. It is a narrow board-specific platform driver with custom register offsets and an unusual GPIO-mediated interrupt polarity scheme.

## Important APIs/Data Structures
`struct rb532_cf_info` stores the mapped register base, the GPIO line used to sense interrupt state, and the actual IRQ number. The important routines are `rb532_pata_irq_handler()`, `rb532_pata_setup_ports()`, `rb532_pata_driver_probe()`, and `rb532_pata_driver_remove()`.

## Control Flow
Probe acquires the MMIO resource, IRQ, and GPIO line, allocates a one-port host, maps the memory window, and calls `rb532_pata_setup_ports()` to override the standard data and error register offsets. The host then runs in PIO mode and delivers interrupts through `rb532_pata_irq_handler()`, which flips the IRQ trigger type between low and high depending on the observed GPIO line level and only forwards to `ata_sff_interrupt()` when the line indicates an asserted interrupt.

## Dependencies
The file depends on libata SFF helpers, platform resources, descriptor-based GPIO APIs, IRQ trigger manipulation, and RouterBoard-specific register offsets from the RC32434 headers. It does not depend on DMA support and uses the 32-bit PIO data-transfer helper.

## Integration Points
The driver is exposed as platform device `pata-rb532-cf` and integrates with whichever board code instantiates that device and provides the GPIO/IRQ wiring. To libata it appears as a single-port PIO-only host with board-specific register mapping.

## Risks
Interrupt correctness depends on the GPIO line faithfully reflecting the true interrupt polarity, and the handler mutates IRQ trigger type at runtime, which is not a common or especially forgiving pattern. The file also overrides the standard data and error addresses to match board-specific buffering, so generic assumptions about ATA register layout do not hold here.

## Test/Build Signals
Successful probe requires all three resources to exist, making missing MMIO, IRQ, or GPIO wiring fail loudly. At runtime, the clearest signal is stable interrupt-driven I/O despite the polarity-flipping handler, since there are few additional debug prints.
