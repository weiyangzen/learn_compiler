# Research: sources/linux/drivers/misc/pch_phub.c

## Purpose
Drives Intel EG20T and ROHM/LAPIS PHUB devices, configuring bridge registers and exposing option-ROM firmware and GbE MAC programming through sysfs.

## Important APIs/Data Structures
`struct pch_phub_reg` stores saved registers, BAR mappings, option-ROM/MAC offsets, IOH type, and PCI device pointer. Key helpers read/write serial ROM bytes, configure GbE serial ROM headers, read/write MAC addresses, and save/restore register state. Sysfs exposes `pch_mac` and binary `pch_firmware`.

## Control Flow
Probe enables the PCI device, requests regions, maps BAR1, then performs device-type-specific setup based on `driver_data`: sysfs file creation, prefetch and interrupt-delay programming, clock quirks, and ROM/MAC offset selection. Firmware sysfs operations map the PCI option ROM, serialize with `pch_phub_mutex`, read or write byte ranges, and unmap. Remove deletes sysfs files and releases PCI mappings/resources.

## Dependencies
Depends on PCI core, sysfs binary attributes, PCI option ROM mapping, I/O accessors, DMI and OF quirks, MAC parsing, Ethernet address formatting, and mutex serialization.

## Integration Points
PCI IDs select EG20T, ML7213, ML7223 bus-m/bus-n, and ML7831 behavior. Device-tree properties can override EG20T prefetch and platform compatibility can force UART clock settings.

## Risks
Option-ROM writes are slow polling operations with timeout and can modify persistent device data. `pch_phub_remove()` removes both sysfs files unconditionally even when some device types did not create `pch_mac`. Bounds checks in firmware read/write are conservative but should be audited around `off + count`.

## Test/Build Signals
Build should register the `pch_phub` PCI driver and modalias table. Runtime tests need hardware-specific coverage for sysfs file presence, ROM signature reads, MAC read/write ordering, suspend/resume register handling, and device-type quirk paths.
