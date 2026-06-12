# Research: sources/linux/drivers/soc/ti/k3-socinfo.c

## Purpose
Registers K3 SoC identity information with the Linux SoC bus by reading the JTAG ID from a wakeup control MMR register and translating the part number and variant into family and silicon revision strings.

## Important APIs/Data Structures
The main data is `k3_soc_ids[]`, revision maps for J721E and AM62LX, JTAG ID bitfield masks, and `struct soc_device_attribute`. Important functions are `k3_chipinfo_probe`, `k3_chipinfo_partno_to_names`, and `k3_chipinfo_variant_to_sr`.

## Control Flow
Probe maps the chip-ID resource, wraps it in a 32-bit regmap, reads the JTAG ID, validates the TI manufacturer field, extracts variant and part number, allocates SoC attributes, fills family/revision/machine strings, and calls `soc_device_register`. Errors free the dynamically allocated revision and attribute object.

## Dependencies
Depends on platform MMIO resources, OF matching for `ti,am654-chipid`, regmap MMIO, root-node `model` property lookup, `soc_device_register`, and kernel allocation helpers.

## Integration Points
The registered SoC bus attributes are consumed by userspace under sysfs and by in-kernel `soc_device_match` users, including `k3-ringacc.c` for revision-specific quirks. The platform driver is registered at `subsys_initcall` time so identity is available early.

## Risks
Unknown part numbers or revision variants fail probe, which can hide SoC metadata from later quirk matching. `machine` points at the root model string rather than a copied allocation, so lifetime relies on OF string storage. New K3 devices require both part number constants and revision mapping updates.

## Test/Build Signals
Build with `CONFIG_SOC_BUS`, OF, and regmap support. Runtime confirmation is the `Family:%s rev:%s JTAGID[...] Detected` log and matching `/sys/devices/soc*` family, revision, and machine attributes on supported K3 hardware.
