# Research: sources/linux/drivers/mtd/chips/jedec_probe.c

## Purpose
This file implements probing for older JEDEC-compatible NOR flash parts that may not expose usable CFI data. It contains a static device database and synthesizes CFI-like geometry so the generic command-set drivers can operate the chip.

## Important APIs and Data Structures
- Device table: `static const struct amd_flash_info jedec_table[]`, covering many AMD-style, Intel-style, SST, ST, Atmel, Fujitsu, and other flash parts.
- Unlock address model: `enum uaddr`, `struct unlock_addr`, and `unlock_addrs[]`.
- Probe helpers: `jedec_read_mfr`, `jedec_read_id`, `jedec_reset`, `jedec_match`, `cfi_jedec_setup`, and `jedec_probe_chip`.
- Registered driver: `jedec_chipdrv` with `.name = "jedec_probe"`.

## Control Flow
`jedec_probe` delegates to `mtd_do_chip_probe` with `jedec_probe_chip`. On the first chip, `jedec_probe_chip` iterates possible unlock address pairs, validates probe offsets, resets the device, enters autoselect mode, reads manufacturer and device IDs, and searches `jedec_table` through `jedec_match`.

`jedec_match` compares IDs according to device width, checks that the part fits in the map, validates compatible device type and unlock addresses, and confirms that IDs disappear after reset to reduce false positives. `cfi_jedec_setup` then allocates `cfi->cfiq`, copies table geometry into the CFI-like structure, records command set and erase regions, stores manufacturer and device IDs, and converts unlock addresses from bytes to device words.

For additional chips, the probe checks that manufacturer and device IDs match the first chip, then performs alias detection against earlier chip locations before marking the chip bitmap.

## Dependencies
This file depends on the generic probe engine in `gen_probe.c`, CFI utility functions for geometry-aware command writes and addresses, MTD map accessors, and command-set drivers selected by the synthesized `P_ID_*` values. It uses many manufacturer constants from CFI headers.

## Integration Points
Map drivers can call `do_map_probe("jedec_probe", map)`. Successful JEDEC setup is intentionally shaped like CFI setup so `gen_probe.c` can dispatch to Intel, AMD, SST, or other command-set handlers without a separate JEDEC MTD operation layer.

## Risks
The static table is the source of truth; missing or wrong entries produce failed probes or incorrect erase geometry. Probing changes flash modes and relies on reset/autoselect behavior that varies by vendor. The code has comments acknowledging imperfect identification and possible need for manually specified parameters. Unlock address handling is especially sensitive for x8 versus x16 operation.

## Test and Build Signals
Build signal is registration of `"jedec_probe"`. Runtime signals include `Found: <part name>` logs, correct command-set dispatch after synthetic CFI setup, rejection of incompatible widths, alias detection logs, and successful erase/write tests on table-supported non-CFI hardware.
