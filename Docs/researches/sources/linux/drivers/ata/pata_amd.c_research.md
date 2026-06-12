# Research: sources/linux/drivers/ata/pata_amd.c

## Purpose
`pata_amd.c` covers classic AMD PCI IDE controllers, Nvidia nForce PATA functions, and a CS5536-compatible path using one timing engine plus per-family quirks. It abstracts the main variation into clock multipliers, enable-bit layouts, cable heuristics, and mode filtering for Nvidia BIOS/ACPI behavior.

## Important APIs and data structures
- `timing_setup()` is the core register-programming helper shared by AMD and Nvidia variants; it computes ATA timing, merges peer constraints, and writes setup/8-bit/data/UDMA timing bytes.
- `amd_pre_reset()` and `nv_pre_reset()` validate port-enable bits before standard prereset.
- `amd_fifo_setup()` disables prefetch/write FIFO when ATAPI devices or broken silicon require it.
- `nv_mode_filter()` combines cached BIOS UDMA state and ACPI GTM results to cap modes on unreliable Nvidia cable-detect paths.
- `nv_host_stop()` restores saved PCI register `0x60` on teardown.
- Distinct `ata_port_operations` tables (`amd33`, `amd66`, `amd100`, `amd133`, `nv100`, `nv133`) encode clock rate and cable behavior.

## Control flow
1. `amd_init_one()` enables the PCI device, classifies the exact controller type from `pci_device_id`, revision, and subsystem data, and selects one `ata_port_info`.
2. AMD chips may clear FIFO/simplex state immediately; Nvidia chips cache PCI register `0x60` into host private data for later mode filtering and restore.
3. Reset uses family-specific enable-bit checks and then standard libata SFF handling.
4. PIO and DMA mode programming funnel through `timing_setup()` with different PCI-register offsets and clock multipliers depending on the selected ops table.
5. Suspend/resume restores FIFO/simplex configuration and resumes the libata host through `amd_reinit_one()`.

## Dependencies
The driver relies on libata timing computation, PCI config-space access, optional ACPI timing queries on Nvidia paths, and generic BMDMA host registration. It inherits mostly from `ata_bmdma32_port_ops` for AMD and `ata_bmdma_port_ops` for Nvidia.

## Integration points
The main integration point is the large `ata_port_info info[10]` table used to map many PCI IDs into a small set of runtime policies. The file also integrates with generic ATA PCI PM and with BIOS/firmware state via Nvidia register caching and ACPI GTM consultation.

## Risks
The biggest risk is that capability detection is heuristic-heavy: revision upgrades, Serenade special-casing, broken FIFO logic, and Nvidia reliance on BIOS-programmed state instead of physical cable detection. A wrong clock multiplier or bad cached UDMA state can silently misprogram timing registers. Mixed ATA/ATAPI channels are also sensitive because FIFO policy is recalculated dynamically.

## Test/build signals
Signals of intended behavior include device-ID fanout, explicit FIFO/simplex reset paths, and debug output in `nv_mode_filter()`. There are no self-tests. Useful validation points are probe classification, cable detection on AMD parts, constrained mode offers on Nvidia parts, DMA operation, and suspend/resume state restoration.
