# Research: sources/linux/drivers/mtd/spi-nor/debugfs.c

## Purpose

`debugfs.c` exposes runtime SPI NOR configuration under debugfs. It creates a global `spi-nor` directory and per-device directories with `params` and `capabilities` files that summarize detected IDs, selected opcodes, protocols, flags, erase maps, and supported read/program modes.

## Important APIs/Data Structures

- `spi_nor_debugfs_register(struct spi_nor *nor)` creates per-device debugfs entries and attaches a devm cleanup action.
- `spi_nor_debugfs_shutdown()` removes the global debugfs root at module exit.
- `spi_nor_params_show()` renders the selected flash parameters, flags, opcodes, protocols, erase commands, chip erase command, and sector map.
- `spi_nor_capabilities_show()` renders hardware-capability-backed read and page-program command tables.
- `snor_f_names[]` maps internal `SNOR_F_*` bit positions to strings and must stay synchronized with `core.h`.
- `spi_nor_protocol_name()` converts `enum spi_nor_protocol` values to strings such as `1S-1S-4S` or `8D-8D-8D`.

## Control Flow

Registration lazily creates the global root directory, registers `spi_nor_debugfs_unregister()` as a device-managed action, then creates a directory named after the device and two read-only files. The `DEFINE_SHOW_ATTRIBUTE` wrappers connect the `seq_file` show functions to debugfs file operations. The show functions walk the already-initialized `nor->params` data and do not perform bus I/O.

## Dependencies

The file depends on debugfs, seq-file helpers through `DEFINE_SHOW_ATTRIBUTE`, SPI/SPI-MEM public headers, MTD SPI NOR definitions, string size formatting, and internal structures from `core.h`. It is compiled only when `CONFIG_DEBUG_FS` makes the prototypes active; otherwise `core.h` provides inline no-op stubs.

## Integration Points

- Called from `spi_nor_probe()` after `spi_nor_scan()` succeeds and before MTD registration returns.
- Device-managed cleanup removes a per-device debugfs directory during driver detach.
- Module exit calls `spi_nor_debugfs_shutdown()` to remove the global root.
- Reads `nor->sfdp`-derived and fixup-derived state after initialization, making it a diagnostic integration point for SFDP, manufacturer fixups, erase-map parsing, and capability negotiation.

## Risks

- The flag-name array omits `SNOR_F_SWAP16` despite the sync comment; unknown set bits are still printed as `1<<n`, but named diagnostics can lag the enum.
- Debugfs output trusts initialized pointers such as `nor->params`, `nor->info`, and `erase_map->regions`; registration must only happen after successful scan.
- The global `rootdir` is shared and lazily initialized without complex lifecycle handling; debugfs tolerates removal patterns, but repeated register/shutdown sequences depend on module lifetime expectations.
- The capabilities view mutates a local copy of `hwcaps`, not device state; this is safe but readers must not interpret missing unknown bits as unsupported when they are printed separately.

## Test/Build Signals

- Build with `CONFIG_DEBUG_FS=y` to compile this implementation and with it disabled to verify the stubs in `core.h`.
- Runtime check: `/sys/kernel/debug/spi-nor/<dev>/params` should list ID, size, address bytes, flags, opcodes, protocols, erase commands, and sector map.
- Runtime check: `/sys/kernel/debug/spi-nor/<dev>/capabilities` should show selected flash-supported read and page-program modes matching SFDP/fixup expectations.
