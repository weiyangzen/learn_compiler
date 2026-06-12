# Research: sources/linux/drivers/mtd/chips/gen_probe.c

## Purpose
This file provides the generic probing engine for CFI-like flash probes. It iterates possible interleave/device-width geometries, identifies chips, allocates `struct cfi_private`, then dispatches to the proper command-set implementation.

## Important APIs and Data Structures
- Public API: `mtd_do_chip_probe(struct map_info *map, struct chip_probe *cp)`.
- Internal discovery: `genprobe_ident_chips` and `genprobe_new_chip`.
- Command-set dispatch: `check_cmd_set` and `cfi_cmdset_unknown`.
- External command-set symbols: `cfi_cmdset_0001`, `cfi_cmdset_0002`, and `cfi_cmdset_0020`.
- Probe abstraction: `struct chip_probe`, whose `probe_chip` callback is supplied by CFI or JEDEC probing files.

## Control Flow
`mtd_do_chip_probe` calls `genprobe_ident_chips`; if successful it stores the returned CFI private data in `map->fldrv_priv`. It then tries the primary command set first and the alternate command set second. If a command-set driver returns an MTD device, the device size is clipped to the map size if needed.

`genprobe_new_chip` tries supported interleave counts from widest to narrowest and device types from the minimum bus-compatible type through x32. On the first matching probe, `genprobe_ident_chips` computes chip shift from device size plus interleave, allocates a bitmap for possible chip locations, probes additional offsets while detecting aliases through the probe callback, and copies discovered chips into a flex-array `struct cfi_private`.

`check_cmd_set` statically calls built-in command-set drivers under relevant `CONFIG_MTD_CFI_*` options, or falls back to symbol lookup and `request_module` for unknown command sets.

## Dependencies
The file depends on MTD CFI declarations, chip-probe callbacks from `cfi_probe.c` and `jedec_probe.c`, command-set driver symbols, bitmap allocation, module symbol lookup, and map geometry helpers.

## Integration Points
CFI and JEDEC probe modules both call `mtd_do_chip_probe`. Command-set drivers receive a fully populated `map->fldrv_priv` and return an MTD device configured for their command protocol. If no command set is supported, this file cleans up `cfi->cfiq`, `cfi`, and `map->fldrv_priv`.

## Risks
The geometry search determines all later command addresses, so false positives are costly. `max_chips` is derived from map size and chipshift; oversized chips are handled by forcing one chip but remain a fragile case. Dynamic command-set lookup requires exact symbol names such as `cfi_cmdset_0020`.

## Test and Build Signals
Build signals include successful static or modular command-set linkage. Runtime validation should show correct probing for CFI and JEDEC devices, multi-chip maps, alias rejection, map-size clipping warnings when appropriate, and proper fallback logs when command-set support is absent.
