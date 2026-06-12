# Research: sources/linux/drivers/firmware/google/vpd.c

## Purpose
Exports Google Vital Product Data from a coreboot CBMEM reference under `/sys/firmware/vpd`.

## Important APIs/data structures
`vpd_cbmem` describes magic, version, RO size, RW size, and blob. `vpd_section` tracks raw section sysfs and parsed key attributes. `vpd_attrib_info` backs each key/value binary attribute.

## Control flow
Probe creates the `vpd` kobject, validates CBMEM magic, maps RO and RW sections, creates `<section>_raw` files, creates `ro`/`rw` directories, decodes entries using `vpd_decode_string()`, and creates one binary sysfs file per valid key. Remove destroys sections and kobject.

## Dependencies
Depends on coreboot bus, memremap, sysfs/kobjects, list management, ctype validation, and local VPD decoder.

## Integration points
Binds to coreboot tag `0x2c`. Provides firmware identity/configuration data to userspace through `/sys/firmware/vpd`.

## Risks
Invalid key names are silently skipped to protect sysfs. Decode errors stop parsing without failing section creation. Firmware-reported section sizes drive memory mappings.

## Test/build signals
Built into composite `vpd-sysfs` with `CONFIG_GOOGLE_VPD`. Runtime signal is `/sys/firmware/vpd/{ro,rw}` and raw files when VPD CBMEM exists.
