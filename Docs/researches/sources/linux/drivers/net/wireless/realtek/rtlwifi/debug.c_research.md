# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/debug.c

## Purpose
`debug.c` implements rtlwifi debug logging and debugfs inspection/control files when `CONFIG_RTLWIFI_DEBUG` is enabled. It provides component/level-filtered logging, hex dump helpers, register dumps, CAM dumps, Bluetooth coexistence display, and debugfs write paths for raw register/H2C/RF commands.

## Important APIs/Data Structures
- `_rtl_dbg_print()` and `_rtl_dbg_print_data()` implement the `rtl_dbg`, `RTPRINT`, and `RT_PRINT_DATA` macros declared in `debug.h`.
- `struct rtl_debugfs_priv` carries the device pointer, read/write callback, and per-file data such as page number or RF path.
- Static debugfs private instances are generated for MAC pages, BB pages, RF paths, CAM ranges, BT coexistence, and write-only control files.
- `rtl_debug_add_one()` and `rtl_debug_remove_one()` manage per-adapter debugfs directories.
- `rtl_debugfs_add_topdir()` and `rtl_debugfs_remove_topdir()` manage the top-level `rtlwifi` debugfs directory.

## Control Flow
Read paths use `single_open()` with `rtl_debug_get_common()`, which dispatches to the stored callback. MAC and BB readers iterate register pages, RF readers iterate RF register paths, CAM readers poll the CAM command register before reading entries, and BT coexistence calls the coexistence display callback only when supported.

Write paths copy a small user buffer, parse hex arguments with `sscanf()`, and dispatch raw operations: `write_reg` writes byte/word/dword MAC or BB registers, `write_h2c` packs up to eight H2C bytes and calls `fill_h2c_cmd()`, and `write_rfreg` calls `rtl_set_rfreg()`.

## Dependencies
The file depends on `wifi.h`, `cam.h`, debugfs, seq_file, current task information, user-copy helpers, register accessors such as `rtl_read_dword()`, RF/BB helpers, and hardware maps in `rtlpriv->cfg->maps`.

## Integration Points
- Probe code calls `rtl_debug_add_one()` after registering hardware; disconnect calls `rtl_debug_remove_one()`.
- Module init/exit can create/remove the top-level debugfs directory.
- Hardware operations provide `get_btc_status()`, `fill_h2c_cmd()`, and register access semantics used by debugfs files.

## Risks
- Debugfs write files allow direct register and RF mutation; misuse can hang hardware or invalidate driver state.
- Per-file `rtl_debugfs_priv` instances are static and get their `rtlpriv` pointer overwritten per adapter, which is risky for multiple simultaneous devices.
- CAM dump polling uses a local countdown variable initialized once before nested loops; if not reset per entry, later polling may be less robust.
- User input buffers are intentionally small and parsed as hex; malformed input returns errors but range validation is minimal.

## Test/Build Signals
- Code is compiled only with `CONFIG_RTLWIFI_DEBUG`; otherwise the interface is replaced by no-op macros in `debug.h`.
- Runtime validation is the presence of `/sys/kernel/debug/rtlwifi/<mac>/` entries, readable register dumps, and successful removal without stale dentries.
