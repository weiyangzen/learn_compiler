# Research: sources/linux/drivers/ata/pata_ns87410.c

## Purpose
- Supports the National Semiconductor NS87410 PATA controller in libata.
- Focuses on a simple but important quirk: timing is programmed per channel rather than per device, so the active device’s timing must be reloaded before command issue.

## Important APIs and Data Structures
- `ns87410_pre_reset()` checks per-port enable bits before standard reset.
- `ns87410_set_piomode()` computes timing via `ata_timing_compute()`, converts it through controller-specific lookup tables, writes timing/IORDY state into PCI config space, and remembers the loaded device in `ap->private_data`.
- `ns87410_qc_issue()` ensures the right timing is loaded for the device receiving the next command.
- `ns87410_port_ops` layers these behaviors over `ata_sff_port_ops`.

## Control Flow
- PCI probe enters `ns87410_init_one()`, which describes a PIO-only port template and delegates setup to `ata_pci_sff_init_one()`.
- On reset, `ns87410_pre_reset()` suppresses absent ports by checking the controller’s enable bits.
- During mode programming, `ns87410_set_piomode()` translates libata timing values into the controller’s compact bitfields and toggles IORDY support in a companion config byte.
- Before each command, `ns87410_qc_issue()` compares the target device with the cached last-timed device and reloads timing if needed before calling `ata_sff_qc_issue()`.

## Dependencies
- Depends on PCI config-space access, libata timing helpers, and the generic PCI-SFF libata setup helper.
- Does not expose DMA support; the `ata_port_info` only advertises PIO modes up to `ATA_PIO3`.

## Integration Points
- Integrates with libata through `ATA_PIO_SHT(DRV_NAME)`, `ata_pci_sff_init_one()`, and a custom `qc_issue` hook.
- Uses libata’s cable-detect and reset scaffolding, adding only the hardware-specific enable/timing logic.

## Risks
- Because timing is channel-global, stale timing state can affect the other device if `qc_issue` does not reload it correctly.
- The bit-packing uses clamped lookup tables rather than direct register math, so subtle changes to timing semantics would be easy to break.
- The driver relies on `adev->pio_mode` being initialized before dynamic reload logic can work as intended.

## Test/Build Signals
- Build success should include probe, timing, and PM helper paths.
- Runtime signals are successful PIO timing transitions across master/slave devices and `-ENOENT` handling for disabled ports.
- No selftests are present; mixed-device accesses are the meaningful functional test because they exercise the timing reload path.
