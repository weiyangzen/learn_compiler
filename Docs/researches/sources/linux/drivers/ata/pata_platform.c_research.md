# Research: sources/linux/drivers/ata/pata_platform.c
## Purpose
This file provides the generic platform-bus PATA helper used by simple embedded ATA controllers. It exports `__pata_platform_probe()` for reuse by other glue drivers and also registers a standalone `pata_platform` platform driver.

## Important APIs/Data Structures
The central pieces are `pata_platform_set_mode()`, `pata_platform_setup_port()`, the exported `__pata_platform_probe()`, and `pata_platform_probe()`. The module parameter `pio_mask` determines which PIO modes the standalone driver advertises, while the helper also supports an explicit `use16bit` choice for callers such as `pata_of_platform`.

## Control Flow
The standalone platform probe validates that the device exposes command and control resources plus an optional IRQ, then delegates to `__pata_platform_probe()`. The helper allocates a one-port libata host, creates a per-port operations table, maps the I/O or MMIO windows, chooses polling mode if no IRQ exists, sets up register offsets with the requested shift, and activates the host.

## Dependencies
This file depends on libata SFF helpers, platform-device resource APIs, and the shared `ata_platform` header for consumer-visible platform data. It is intentionally PIO-only and uses `ata_sff_data_xfer` or `ata_sff_data_xfer32` rather than any DMA engine path.

## Integration Points
`__pata_platform_probe()` is exported for other drivers in the ATA tree, which makes this file a common integration point rather than just a leaf driver. The standalone driver also supports plain platform devices named `pata_platform` and can work with either I/O-port or MMIO resource types.

## Risks
The custom `set_mode` callback intentionally lies to libata by pinning devices to PIO in software while preserving any board-specific timing already programmed by firmware, so it assumes the platform has already done the real tuning. The helper also fabricates a writable `ata_port_operations` per port, which is flexible but adds another place where callers can end up with inconsistent state if resources or width assumptions are wrong.

## Test/Build Signals
The `pio_mask` module parameter is the clearest build/runtime knob because it directly changes the advertised PIO capabilities. Runtime logs also describe whether the host is using MMIO or ioport access and whether polling mode was chosen because no IRQ resource was present.
