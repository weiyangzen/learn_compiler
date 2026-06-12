# Research: sources/linux/drivers/ata/pata_via.c

## Purpose
This file implements a broad-spectrum VIA PATA driver spanning many southbridge generations from MWDMA-only parts to UDMA133-era controllers. It identifies the actual bridge revision, applies FIFO/clock fixups, computes timing from libata timing formulas, handles cable quirks, and works around controller-specific taskfile and DMA issues.

## Important APIs/data structures
- `struct via_isa_bridge`: master capability table keyed by bridge ID, revision range, UDMA mask, and quirk flags.
- `struct via_port`: stores `cached_device` to work around a controller bug where changing `IEN` can reset the device register.
- `via_cable_detect()`: handles DMI overrides, SATA/PATA combo cases, old-controller defaults, and 80-wire BIOS/ACPI indicators.
- `via_pre_reset()`: respects enable-bit quirks unless the bridge family lacks those bits.
- `via_do_set_mode()`: central timing calculator using `ata_timing_compute()` and `ata_timing_merge()` to program setup, 8-bit, active/recovery, and UDMA timing registers.
- `via_set_piomode()` / `via_set_dmamode()`: wrappers over `via_do_set_mode()`.
- `via_mode_filter()`: disables UDMA for a known-bad SSD on 82C586 and forces PIO for ATAPI DMA on some systems/controllers.
- `via_tf_load()`: custom taskfile load preserving device register state around ctl writes.
- `via_port_start()`: allocates `struct via_port` after generic BMDMA start.
- `via_config_fifo()` / `via_fixup()`: configure FIFO split and 66 MHz clock enable/disable based on quirks.
- `via_init_one()`: identifies the effective bridge, selects one of several capability profiles, applies fixups, and registers the host.

## Control flow
Probe starts in `via_init_one()`, which enables the device, optionally masks out the second channel for single-channel IDs, and searches the `via_isa_bridges` table by locating matching southbridge functions and comparing revisions. After validating enabled channels, it selects the correct `ata_port_info` variant from MWDMA-only through UDMA133, runs `via_fixup()`, and calls `ata_pci_bmdma_init_one()`. During runtime, libata uses `via_pre_reset()` for probe gating, `via_cable_detect()` for cable classification, `via_do_set_mode()` through the PIO/DMA wrappers for timing programming, `via_tf_load()` to work around ctl/device register interaction, and `via_mode_filter()` to remove unsafe modes. Resume replays `via_fixup()` before `ata_host_resume()`.

## Dependencies
- PCI bridge discovery and config-space programming.
- DMI system matching for ATAPI DMA and cable quirks.
- libata timing helpers `ata_timing_compute()` and `ata_timing_merge()`.
- Generic libata BMDMA and SFF infrastructure.

## Integration points
- Registered as PCI driver `pata_via` for several VIA IDE PCI IDs, including single-channel variants.
- Uses host `private_data` to carry the matched `via_isa_bridge` entry into callbacks.
- Integrates with ACPI cable detection fallback via `ata_acpi_cbl_pata_type()`.
- Resume hook `via_reinit_one()` reapplies bridge-specific FIFO/clock setup.

## Risks
- A large quirk matrix drives behavior; incorrect bridge identification would misprogram timing or cable policy.
- The custom taskfile load indicates real controller register coherency issues; bypassing it would be unsafe.
- Some controllers need disabled IRQ unmasking or clock suppression, reflecting fragile hardware behavior.
- Mode filtering depends on exact identify strings and DMI signatures for specific problematic systems/devices.

## Test/build signals
- Capability profiles cover MWDMA-only, UDMA33, UDMA66, UDMA100, and UDMA133.
- Standard `module_pci_driver` integration plus explicit PM resume re-fixup.
- Presence of DMI-based runtime workarounds is a strong signal that regressions may be platform-specific.
