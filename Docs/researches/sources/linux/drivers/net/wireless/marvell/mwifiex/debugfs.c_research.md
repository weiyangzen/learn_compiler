# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/debugfs.c

## Purpose

`debugfs.c` exposes mwifiex diagnostic and low-level control files under debugfs. It provides per-interface files for driver information, firmware/statistics logs, histograms, debug counters, register access, memory access, EEPROM reads, host-sleep config, debug-mask control, firmware extended version strings, timeshare coexistence, and manual reset.

## Important APIs/Data Structures

- `mwifiex_debugfs_init()` creates the top-level `mwifiex` debugfs directory; `mwifiex_debugfs_remove()` removes it.
- `mwifiex_dev_debugfs_init(struct mwifiex_private *priv)` creates a per-netdev directory and files; `mwifiex_dev_debugfs_remove()` removes the per-device tree.
- Read handlers include `mwifiex_info_read()`, `getlog_read()`, `histogram_read()`, `debug_read()`, `regrdwr_read()`, `debug_mask_read()`, `verext_read()`, `memrw_read()`, `rdeeprom_read()`, `hscfg_read()`, and `timeshare_coex_read()`.
- Write handlers include `histogram_write()`, `regrdwr_write()`, `debug_mask_write()`, `verext_write()`, `memrw_write()`, `rdeeprom_write()`, `hscfg_write()`, `timeshare_coex_write()`, and `reset_write()`.
- File-operation macros generate `struct file_operations` instances and `MWIFIEX_DFS_ADD_FILE()` creates files with `priv` as `private_data`.
- Static saved command state exists for register and EEPROM requests: `saved_reg_type`, `saved_reg_offset`, `saved_reg_value`, `saved_offset`, and `saved_bytes`.

## Control Flow

Initialization creates the top-level directory once, then per-interface setup creates a directory named after the netdev and registers all supported files. Each read handler formats driver state into a temporary page or stack buffer and returns through `simple_read_from_buffer()`. Each write handler parses user input from a bounded `memdup_user_nul()` or kernel conversion helper, updates saved state or sends firmware commands, and returns either count or an errno.

The register access flow is split: writing `regrdwr` stores type/offset/value, and reading performs either write confirmation or a firmware-backed read. EEPROM follows a similar write-request/read-result model. Memory access sends `HostCmd_CMD_MEM_ACCESS` immediately on write and reads back the saved `priv->mem_rw` result. Host-sleep config parses conditions/gpio/gap, optionally fetches current config for partial updates, sends host-sleep parameters, and invokes host sleep. Timeshare coexistence is gated to firmware API v15 and uses `HostCmd_CMD_ROBUST_COEX`. Reset parses a boolean true and calls `adapter->if_ops.card_reset` when present.

## Dependencies

The file depends on `main.h` and `11n.h`, kernel debugfs APIs, page allocation, user-copy helpers, netdevice stats, multicast list iteration, atomic histogram counters, firmware command helpers, stats/BSS/debug info providers, EEPROM/register/memory command helpers, host-sleep helpers, and adapter interface reset callbacks.

## Integration Points

- Debugfs files are created from `cfg80211.c` during virtual interface creation and removed during interface deletion.
- Command/event infrastructure is used through `mwifiex_send_cmd()` for memory access, coexistence, and host-sleep operations.
- Driver statistics are gathered through helper APIs such as `mwifiex_get_bss_info()`, `mwifiex_get_stats_info()`, `mwifiex_get_debug_info()`, `mwifiex_debug_info_to_buffer()`, `mwifiex_get_ver_ext()`, `mwifiex_reg_read/write()`, and `mwifiex_eeprom_read()`.
- Manual reset integrates with the bus-specific `card_reset` callback.

## Risks

Debugfs is privileged diagnostic surface but still parses user input and can trigger firmware memory/register operations and card reset. Static saved register/EEPROM state is global to the module rather than per-interface, so concurrent accesses across devices can race or cross-contaminate requests. Many output paths write into one page with repeated `sprintf`; large multicast lists, histograms, or debug content could approach page limits. Host-sleep writes can alter power state from debugfs with limited validation. Some handlers return `-1` instead of a conventional errno after firmware command failure.

## Test/Build Signals

Build coverage requires `CONFIG_DEBUG_FS`. Runtime signals include creation of `/sys/kernel/debug/mwifiex/<netdev>/` entries, readable `info`, `debug`, `getlog`, and `histogram` output, histogram reset on write, debug mask read/write round trips, register/EEPROM/memory command paths returning expected values, host-sleep config read/write behavior, coexistence returning `-EOPNOTSUPP` on non-v15 firmware, and reset invoking the bus reset callback only when true is written.
