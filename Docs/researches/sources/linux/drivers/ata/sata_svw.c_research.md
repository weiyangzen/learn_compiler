# Research: sources/linux/drivers/ata/sata_svw.c

## Purpose

`sata_svw.c` supports ServerWorks and Apple K2 SATA controllers. It mainly adapts these hosts' MMIO taskfile and BMDMA model to libata, handles controller-specific reset ordering, limits ATAPI DMA on affected hardware, and exposes OF-based port information on Apple systems.

## Important APIs And Data Structures

- `k2_port_info[]` captures controller variants, including 4-port, 8-port, alternate BAR position, and `K2_FLAG_NO_ATAPI_DMA`.
- `k2_sata_ops` overrides soft/hard reset, taskfile load/read, status read, ATAPI DMA policy, BMDMA setup/start, and SCR access.
- `k2_sata_check_atapi_dma()` whitelists a limited set of ATAPI read/write commands for DMA and can disable ATAPI DMA entirely.
- `k2_sata_tf_load()` and `k2_sata_tf_read()` are custom because the controller uses 16-bit MMIO taskfile access.
- `k2_bmdma_setup_mmio()` and `k2_bmdma_start_mmio()` enforce a command ordering that avoids data corruption on very fast devices.
- `k2_sata_show_info()` exports Open Firmware port paths through the SCSI host `show_info` hook.

## Control Flow

1. `k2_sata_init_one()` chooses the variant-specific port count and BAR position, allocates the libata host, enables the device, maps the chosen BAR, assigns per-port MMIO offsets with `k2_sata_setup_port()`, sets the DMA mask, applies a controller register quirk, clears stale SATA errors, and activates the host.
2. Normal SCR access goes through `k2_sata_scr_read()`/`write()`, while reset paths first clear any running DMA via `k2_sata_softreset()` or `k2_sata_hardreset()`.
3. For DMA I/O, `k2_bmdma_setup_mmio()` loads the PRD and optionally issues the command, while `k2_bmdma_start_mmio()` starts DMA first for ATA DMA commands to avoid controller confusion on very fast reads.
4. ATAPI DMA permission is decided per-command by `k2_sata_check_atapi_dma()`.

## Dependencies

- Depends on PCI libata BMDMA/SFF infrastructure and Open Firmware helpers for informational reporting.
- Uses standard libata interrupt handling (`ata_bmdma_interrupt`) rather than a custom IRQ path.
- Relies on Apple/ServerWorks-specific register layout and BAR selection logic.

## Integration Points

- Integrates with PCI enumeration for several Apple/ServerWorks/BCM IDs.
- Uses the OF device tree to surface a `devspec` string for each port in SCSI host info, which is valuable on PowerPC Apple systems.
- Connects directly to generic libata host activation and SCSI translation.

## Risks

- The careful DMA-start ordering is a hardware corruption workaround; changing it risks subtle data errors rather than immediate failures.
- ATAPI DMA support is intentionally narrow and controller-variant dependent.
- BAR position and port-count differences are encoded in flags, so variant misclassification would break address mapping outright.

## Test/Build Signals

- Built as a PCI SATA driver in `drivers/ata`.
- Useful validation includes ATA DMA reads/writes on fast disks, ATAPI read/write command coverage, and bring-up on both 4-port and 8-port variants.
- On OF-based systems, `show_info` output is an extra runtime signal that port-to-device-tree matching works.
