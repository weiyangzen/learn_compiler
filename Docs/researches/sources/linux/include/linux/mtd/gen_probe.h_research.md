# Research: sources/linux/include/linux/mtd/gen_probe.h

## Purpose
Declares the generic map-based flash probing interface used to identify CFI or JEDEC chips and return an MTD device.

## Important APIs/data structures
`struct chip_probe` names a probe method and supplies `probe_chip(map, base, chip_map, cfi)`. `mtd_do_chip_probe()` applies a probe implementation to a `struct map_info` and returns a populated `struct mtd_info` when a chip is recognized.

Local declaration scan: 1 macros, 2 struct declarations, 0 enum declarations. Notable declarations include structs `chip_probe`, `mtd_info`.

## Control flow
A map driver creates `struct map_info`, selects a `chip_probe`, and calls `mtd_do_chip_probe()`. The probe callback tests candidate bases, updates the chip bitmap and CFI private data, and the generic path builds the final MTD chip driver binding.

## Dependencies
Includes `flashchip.h`, `map.h`, `cfi.h`, and `linux/bitops.h`; it depends on `struct map_info`, `struct flchip`, and `struct cfi_private` being provided by those headers. Direct include scan: `<linux/mtd/flashchip.h>`, `<linux/mtd/map.h>`, `<linux/mtd/cfi.h>`, `<linux/bitops.h>`.

## Integration points
Sits between board map drivers and CFI/JEDEC chip drivers, letting multiple probe algorithms share the same map access layer and MTD registration flow.

## Risks
Probe callbacks mutate shared chip maps and CFI state; incorrect base or width assumptions can alias chips or miss interleaved devices. Probe names also need to match registered chip-driver expectations.

## Test/build signals
Build signals are CFI/JEDEC probe driver compilation. Runtime signals are successful `do_map_probe()` paths on memory-mapped flash and correct chip count/geometry discovery.
