# Research: sources/linux/include/uapi/linux/edd.h

## Purpose
This header defines Enhanced Disk Drive BIOS data structures and constants used to carry BIOS INT 13h disk information from early x86 boot code into the kernel and userspace-visible firmware data.

## Important APIs/data structures
Constants identify boot parameter offsets (`EDDNR`, `EDDBUF`, MBR signature buffers), INT 13h function numbers, magic values, maximum counts, and feature flags. `struct edd_device_params` is a packed BIOS parameter layout with geometry, sector count, bytes per sector, host bus type, interface type, and unions for interface and device paths. `struct edd_info` wraps BIOS device number, version, support flags, legacy geometry, and parameters. `struct edd` aggregates MBR signatures and up to `EDDMAXNR` EDD entries.

## Control flow
Early x86 boot code gathers BIOS disk data into fixed boot parameter locations. Kernel setup code transfers that scratch data into the EDD structures, and firmware code can use it to identify BIOS-enumerated boot disks and match MBR signatures.

## Dependencies
The header includes `linux/types.h` and uses packed attributes extensively. Some constants are available even for assembly, while C structures are hidden behind `#ifndef __ASSEMBLY__`.

## Integration points
It integrates with x86 boot protocol data, firmware disk identification, BIOS boot disk matching, and legacy INT 13h disk geometry handling.

## Risks
The comments warn that setup code is very sensitive to structure size. Any change to packing, field widths, or constants can break early boot data transfer. The data reflects BIOS enumeration and legacy geometry, so it may not match modern OS-level device topology exactly.

## Test/build signals
Build checks should validate packed structure sizes and offsets against boot protocol expectations. Runtime validation on x86 can compare collected EDD entries and MBR signatures against detected block devices and ensure no more than `EDDMAXNR` entries are consumed.
