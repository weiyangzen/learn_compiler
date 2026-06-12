# Research: sources/linux/drivers/soc/loongson/loongson2_guts.c

## Purpose
This file implements the Loongson-2 Global Utilities register block driver for SoC identification. It reads the SVR register, matches known die attributes, formats SoC family/id/revision, and registers a SoC bus device.

## Important APIs and Data Structures
`struct scfg_guts` models the GUTS register layout, and the global `guts` stores the mapped register block and endianness. `struct loongson2_soc_die_attr` maps SVR masks to die names. The driver uses `soc_device_register` and `soc_device_unregister`.

## Control Flow
Probe allocates `guts`, records `little-endian`, maps the register resource, reads the root model or compatible, reads SVR with the configured endianness, matches a known die, fills the static `soc_dev_attr`, registers the SoC device, and logs machine/family/id/revision. Remove unregisters the SoC device. Driver registration occurs at `core_initcall`.

## Dependencies
The driver depends on LoongArch or compile-test build support, OF address/platform APIs, MMIO, and SoC bus support. It matches `loongson,ls2k-chipid`.

## Integration Points
The SoC bus exposes Loongson-2 identity to user space. The GUTS register block may later become a shared access point for additional firmware or feature configuration.

## Risks
Global static `soc_dev_attr`, `soc_dev`, and `guts` imply a single instance. If the root node lacks model and compatible strings, the machine field may remain unset. Unknown SVR values still register a generic "Loongson" family. Endianness must match hardware.

## Test and Build Signals
Build with `CONFIG_LOONGSON2_GUTS`. Runtime signals include the machine, family, id, and revision logs and a populated SoC bus device. Negative tests should cover missing resources and unknown SVR values.
