# Research: sources/linux/drivers/ata/pata_cs5536.c

## Purpose
`pata_cs5536.c` drives the CS5536 IDE controller, which may need either PCI-dword access or direct MSR programming because some BIOSes virtualize the timing registers incorrectly. The driver therefore abstracts register access behind read/write helpers and layers in a DMI quirk that disables UDMA on faulty hardware.

## Important APIs and data structures
- `use_msr` is a module parameter that forces MSR-based access on 32-bit x86 when PCI virtualization is unreliable.
- `cs5536_read()` and `cs5536_write()` are the key abstraction points over PCI-dword versus MSR-backed register access.
- `cs5536_program_dtc()` updates per-device drive timing fields shared by both PIO and MWDMA setup.
- `cs5536_set_piomode()` programs drive, address, and command timing bits across `DTC` and `CAST`.
- `cs5536_set_dmamode()` updates either UDMA timing bytes in `ETC` or MWDMA timing through `DTC`.
- `udma_quirk_dmi_table` disables UDMA on specific Bachmann OT200 systems.

## Control flow
1. Probe chooses either the normal or no-UDMA `ata_port_info` based on DMI quirks, always disables the second port by using `ata_dummy_port_info`, and optionally announces forced MSR use.
2. It reads the controller configuration register through `cs5536_read()` and aborts if the BIOS left the channel disabled.
3. Libata then drives mode setup through the normal port ops, but every timing write routes through the register-access abstraction.
4. PIO setup computes the slower command mode across peer devices, while DMA setup distinguishes UDMA timing updates from MWDMA timing updates.
5. PM is delegated to generic ATA PCI helpers.

## Dependencies
The driver depends on PCI config-space dword writes, optional x86 MSR access, DMI matching, and libata BMDMA32 port operations. It intentionally avoids byte/word PCI timing accesses because firmware emulation may mishandle them.

## Integration points
The source integrates cleanly with libata's generic PCI BMDMA attach path, but its hardware integration is guarded by the `cs5536_read`/`write` abstraction so one driver can survive different firmware implementations.

## Risks
Firmware quality is the main risk area. The need for a forced `msr` parameter means some systems cannot safely use the virtual PCI IDE registers. The DMI UDMA quirk also indicates that board-level wiring can invalidate nominal controller capability. Because only full dword accesses are considered safe, partial-register refactors would be dangerous.

## Test/build signals
Signals include the user-visible `msr` module parameter, DMI-based capability downgrade, and an explicit “disabled by BIOS” failure path. There are no embedded tests. Important validation points are PCI versus MSR access modes, DMI quirk application, and correct single-port attach behavior.
