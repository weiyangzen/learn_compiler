# Research: sources/linux/drivers/ata/ata_piix.c

## Purpose
`ata_piix.c` is the Intel PIIX/ICH IDE-mode ATA driver for both legacy PATA controllers and Intel SATA controllers operating behind IDE emulation. It packages a large controller-ID table, chipset timing logic, SATA port-mapping logic, SIDPR SCR access for newer chipsets, and a substantial quirk layer for suspend, Hyper-V, BIOS bugs, and platform errata.

## Important APIs and Data Structures
- `struct piix_host_priv`: host-private state carrying the active SATA port map, a saved `PIIX_IOCFG` snapshot, and optional SIDPR MMIO base.
- `struct piix_map_db`: describes chipset-specific SATA port-map decoding, the PCS enable mask, and the four-entry logical port mapping table.
- `piix_port_info[]`: per-controller capability templates selecting flags, masks, and the appropriate `ata_port_operations`.
- PATA timing helpers:
  - `piix_set_timings()`
  - `piix_set_piomode()`
  - `do_pata_set_dmamode()`
  - `piix_set_dmamode()` / `ich_set_dmamode()`
- SATA/SIDPR helpers:
  - `piix_init_sata_map()`
  - `piix_init_pcs()`
  - `piix_init_sidpr()`
  - `piix_sidpr_scr_read()` / `piix_sidpr_scr_write()`
- Lifecycle hooks:
  - `piix_init_one()`
  - `piix_remove_one()`
  - `piix_pci_device_suspend()` / `piix_pci_device_resume()`

## Control Flow
Probe starts in `piix_init_one()`. It prints the version once, blocks hotplugged late attachment for post-ICH5 SATA devices, optionally marks known-bad poweroff systems to suppress spindown, copies a controller-specific `piix_port_info` template into two local port descriptors, and enables the PCI device via `pcim_enable_device()`.

Next the driver allocates `piix_host_priv` and snapshots `PIIX_IOCFG`. If the device is an ICH6R capable of AHCI or IDE ownership, `piix_disable_ahci()` clears the AHCI enable bit before libata host setup. SATA controllers then decode BIOS port routing through `piix_init_sata_map()`, which can transform a nominal SATA port into IDE compatibility channels or unavailable/reserved slots, and log the resulting topology.

`ata_pci_bmdma_prepare_host()` allocates the libata host. For SATA parts, `piix_init_pcs()` ensures ports are enabled in the ICH5 PCS register, and `piix_init_sidpr()` probes BAR5 index/data registers to see whether SCR access works. If SIDPR succeeds, ports are switched to `piix_sidpr_sata_ops`, and slave links are created for ports that can expose two SATA targets through IDE emulation.

The remaining probe steps apply chipset and platform quirks: clear IOCFG bit 18 on affected Clevo laptops, forcibly re-enable INTx on controllers with disabled interrupt delivery, disable DMA on systems affected by Intel 450NX errata, set `ATA_HOST_PARALLEL_SCAN`, and optionally mark Hyper-V guests with `ATA_HOST_IGNORE_ATA` so only paravirtual storage is used. Final activation is delegated to `ata_pci_sff_activate_host()`.

Runtime behavior splits by controller family:
- PATA mode programs PCI timing registers in `piix_set_timings()` and `do_pata_set_dmamode()`, with serialized config writes under `piix_lock`.
- SATA IDE-emulation mode uses BMDMA taskfile operation plus optional SIDPR SCR access and LPM wiring.
- Suspend/resume either uses libata's PCI suspend helpers or a "broken suspend" path that preserves state without disabling the PCI function for known Toshiba/Sony systems.

## Dependencies
- PCI core for config-space programming, BAR mapping, and power-state transitions.
- libata SFF/BMDMA infrastructure including `ata_pci_bmdma_prepare_host()`, `ata_pci_sff_activate_host()`, `ata_bmdma_interrupt`, and reset helpers.
- DMI matching for machine-specific suspend, poweroff, cable-detect, and Hyper-V quirks.
- Tracepoint support via `trace/events/libata.h` for BMDMA status visibility.
- Optional PM code under `CONFIG_PM_SLEEP` and Hyper-V interaction under `CONFIG_HYPERV_STORAGE`.

## Integration Points
- Registers as PCI driver `piix_pci_driver`.
- Uses multiple `ata_port_operations` variants: `piix_sata_ops`, `piix_pata_ops`, `ich_pata_ops`, `piix_vmw_ops`, and `piix_sidpr_sata_ops`.
- Integrates with libata's slave-link support when SIDPR-backed SCR access allows separate master/slave SATA link modeling.
- Coordinates driver ownership with AHCI by disabling AHCI mode on specific dual-personality controllers.
- Influences system-wide ATA enumeration by setting `ATA_HOST_IGNORE_ATA` on some Hyper-V guests.

## Risks
- The driver contains extensive platform heuristics and DMI-based exceptions; misidentification can change suspend, poweroff, or enumeration semantics unexpectedly.
- `piix_disable_ahci()` accesses BAR5 before normal PCI enablement and explicitly notes this as a bug that works only because firmware usually preconfigured the device.
- SATA mapping depends on BIOS-programmed PMR and PCS values; invalid or stale firmware state can produce missing or misrouted ports.
- PATA timing paths directly manipulate shared PCI config registers, so register programming bugs affect both devices on a channel and rely on `piix_lock` for correctness.
- SIDPR probing writes to SCR control to validate access; on unusual firmware or hardware this could interact with existing power-management policy.

## Test and Build Signals
- Module init/exit explicitly register and unregister the PCI driver, so standalone build coverage includes the full probe table and PM hooks.
- `CONFIG_PM_SLEEP` gates nontrivial suspend/resume logic, making PM-enabled builds materially different from minimal builds.
- `CONFIG_HYPERV_STORAGE` changes guest enumeration behavior through `piix_ignore_devices_quirk()`.
- The source embeds many `dev_info()`, `dev_warn()`, and `dev_err()` messages around mapping, errata, SIDPR, and quirk paths; these are the primary runtime validation signals exposed by the file itself.
