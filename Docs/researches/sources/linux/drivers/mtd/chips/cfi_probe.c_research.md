# Research: sources/linux/drivers/mtd/chips/cfi_probe.c

## Purpose
This file implements generic CFI chip probing. It detects the `QRY` signature, reads the core CFI identification table, discovers manufacturer and device IDs, applies early fixups, and registers the `"cfi_probe"` chip-probe driver.

## Important APIs and Data Structures
- Main probe function: `cfi_probe(struct map_info *map)`, which delegates to `mtd_do_chip_probe`.
- Probe callback: `cfi_probe_chip`, stored in `struct chip_probe cfi_chip_probe`.
- CFI setup helper: `cfi_chip_setup`, which allocates and fills `struct cfi_ident`.
- Early fixup table: `struct cfi_early_fixup` and `cfi_early_fixup_table`, currently adjusting AMD/Spansion S70GL02GS geometry.
- XIP helper macros wrap query entry/exit when `CONFIG_MTD_XIP` is enabled.

## Control Flow
`cfi_probe` hands the map and CFI probe callback to `mtd_do_chip_probe`. The generic prober tries interleave and device-width permutations, calling `cfi_probe_chip` at base zero and then at possible chip offsets.

`cfi_probe_chip` rejects bases outside the map, enters CFI query mode via `cfi_qry_mode_on`, and on the first chip calls `cfi_chip_setup`. Later calls compare against known chips and use `cfi_qry_present` plus query-mode exit to detect aliases. Non-alias chips are marked in the chip bitmap and counted.

`cfi_chip_setup` reads erase-region count, allocates `cfi->cfiq`, copies the CFI table out of query space, byte-swaps fields, derives unlock addresses for old SST parts, enters autoselect mode to read manufacturer and device IDs, applies AMD extended ID handling, exits query mode, and applies early fixups.

## Dependencies
The code depends on `gen_probe.c` for geometry iteration and command-set dispatch, and on `cfi_util.c` for query-mode helpers and geometry-aware command writes. It uses MTD map accessors, CFI constants, optional XIP hooks, kernel allocation APIs, and module registration through `register_mtd_chip_driver`.

## Integration Points
The module registers an `mtd_chip_driver` named `"cfi_probe"`. Board or map drivers can call `do_map_probe("cfi_probe", map)` to invoke it. Successful probing leaves `map->fldrv_priv` populated with `struct cfi_private`; `gen_probe.c` then dispatches to the primary or alternate command-set driver such as Intel, AMD, or STAA.

## Risks
Probe mode changes are invasive because command writes affect real flash state; failures must reliably restore read mode, especially with XIP. Alias detection can be confused by flash contents that happen to contain `QRY`. The code assumes enough mapped address space for unlock and query offsets. Incorrect early fixups can change chip count and erase geometry before MTD creation.

## Test and Build Signals
Build signal is module compilation and registration of `"cfi_probe"`. Runtime signals include logs showing found device width, bank width, manufacturer ID, chip ID, and alias detection. Hardware tests should cover single and multiple chips, interleaved banks, SST old command entry, AMD extended JEDEC ID reads, and XIP-enabled builds.
