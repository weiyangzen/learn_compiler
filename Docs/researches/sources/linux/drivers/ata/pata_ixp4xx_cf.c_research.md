# Research: sources/linux/drivers/ata/pata_ixp4xx_cf.c

## Purpose
- Supports a CompactFlash device wired in TrueIDE mode to the Intel IXP4xx expansion bus.
- Adapts libata PIO operation to a controller that needs dynamic switching between 8-bit command timing and 16-bit data timing on the external expansion bus.

## Important APIs and Data Structures
- `struct ixp4xx_pata` stores the libata host, syscon/regmap handle for expansion-bus timing registers, the chip-select timing register offset, and mapped command/control regions.
- `ixp4xx_set_8bit_timing()` and `ixp4xx_set_16bit_timing()` program expansion-bus timing and bus-width bits for command vs. data phases.
- `ixp4xx_mmio_data_xfer()` is the main custom data path; it temporarily switches the expansion bus to 16-bit mode, performs the transfer, then restores 8-bit mode.
- `ixp4xx_setup_port()` also handles little-endian address swizzling specific to IXP4xx.

## Control Flow
- Probe starts in `ixp4xx_pata_probe()`, which allocates private state, locates the parent syscon regmap, infers the command chip-select index from the DT `reg` property, allocates a one-port libata host, maps the two MMIO resources, and configures the IRQ type.
- `ixp4xx_setup_port()` populates libata IO addresses from the mapped command/control windows and adjusts them for IXP4xx little-endian bus layout when needed.
- During operation, `ixp4xx_set_piomode()` configures the default 8-bit command timing, while `ixp4xx_mmio_data_xfer()` temporarily promotes the bus to 16-bit timing around actual payload transfers and handles trailing odd bytes explicitly.
- The driver activates the port with `ata_sff_interrupt` and removes it through the generic `ata_platform_remove_one()`.

## Dependencies
- Depends on devicetree, platform resources, `regmap`/`syscon`, IRQ configuration, and libata SFF helpers.
- Explicitly uses PIO only and marks the port `ATA_FLAG_NO_ATAPI`.

## Integration Points
- Integrates with libata through `ATA_PIO_SHT(DRV_NAME)`, custom `sff_data_xfer`, and standard `ata_host_activate()`.
- Integrates with the SoC expansion bus by updating chip-select timing fields in a syscon register bank rather than writing controller-local ATA timing registers.

## Risks
- The data path changes bus width under `ap->lock`; missing a restore path or mishandling odd-byte transfers would corrupt subsequent command traffic.
- The address-xor swizzling is architecture-specific and easy to break if the MMIO model changes.
- Device tree contents are critical because the driver infers which chip-select timing register to program from the resource description.

## Test/Build Signals
- Build coverage should include the regmap/syscon dependency path and the little-endian conditional address fixups.
- Runtime signals include the `dev_info()` message reporting which chip-select is used for timing configuration and successful PIO command/data traffic.
- No local tests exist; key validation points are odd-length transfers, interrupt handling, and correct command/data mode switching.
