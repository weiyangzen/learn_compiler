# Research: sources/linux/drivers/ssb/pci.c

## Purpose
This file implements PCI-host access for SSB buses. It switches SSB cores through PCI BAR windows, controls PCI crystal power, reads and writes SPROM, extracts board invariants, provides SSB bus operations over PCI config/MMIO, and exposes a PCI sysfs SPROM attribute.

## Important APIs/Data Structures
Important APIs include `ssb_pci_switch_coreidx()`, `ssb_pci_switch_core()`, `ssb_pci_xtal()`, `ssb_pci_get_invariants()`, `ssb_pci_init()`, `ssb_pci_exit()`, and `ssb_pci_ops`. Internal helpers include SPROM CRC/read/write/extract functions for revisions 1, 2, 3, 4, 5, and 8, plus PCI config-space and block I/O accessors.

## Control Flow
Core switching updates PCI BAR0 window registers under `bar_lock`, records the mapped device, and supports switching by device or index. SPROM handling reads words, validates CRC, falls back across supported sizes/revisions, and populates `struct ssb_sprom` with MAC addresses, board flags, power info, antenna gains, and per-band data. `ssb_pci_get_invariants()` combines SPROM and board info. `ssb_pci_init()` sets up PCI resources and creates the admin `ssb_sprom` sysfs attribute; exit removes it.

## Dependencies
The file depends on the PCI core, SSB register definitions, SPROM layout constants, CRC helpers implemented locally, device attributes, and SSB block I/O when enabled.

## Integration Points
`main.c` uses `ssb_pci_ops` and `ssb_pci_get_invariants()` for PCI-backed SSB bus registration. PCI bridge code registers Broadcom 43xx devices so this host path can scan them. The sysfs SPROM attribute allows privileged inspection and updates through the PCI parent device.

## Risks
SPROM parsing is revision- and size-sensitive; invalid CRCs or unsupported revisions prevent reliable invariants. SPROM writes can permanently alter board calibration data. BAR switching must be serialized and correct for every core access. Crystal control uses PCI GPIO bits and may affect power state if called in the wrong order.

## Test/Build Signals
Build with `CONFIG_SSB_PCIHOST`, `CONFIG_SSB_SPROM`, and optionally `CONFIG_SSB_BLOCKIO`. Runtime checks include core switching across all discovered devices, SPROM CRC validation and fallback sizing, sysfs `ssb_sprom` read/write permissions, PCI config and MMIO access widths, crystal on/off sequencing, and extracted invariants matching known board data.
