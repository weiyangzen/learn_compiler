# Research: sources/linux/drivers/net/wireless/realtek/rtw88/debug.c

## Purpose
`debug.c` implements the optional debugfs surface and runtime debug logging for the rtw88 driver. When `CONFIG_RTW88_DEBUGFS` is enabled it exposes register, RF, firmware, coexistence, PHY, reserved-page, EDCCA, firmware-crash, fixed-rate, and dynamic-management controls. When `CONFIG_RTW88_DEBUG` is enabled it provides `rtw_dbg()` as the mask-gated debug printer used by the rest of this subset.

## Important APIs/Data Structures
- `struct rtw_debugfs_priv` stores the per-file callbacks and callback-specific state, including register read parameters, RF path/address/mask, reserved-page dump offsets, and DM capability bits.
- `struct rtw_debugfs` is a concrete collection of all debugfs entries allocated per `rtw_dev`.
- `rtw_debugfs_init()` allocates the template, creates the `rtw88` debugfs directory, and registers basic, section-0, and section-1 files.
- `rtw_debugfs_deinit()` frees the per-device debugfs state.
- `rtw_debugfs_get_simple_phy_info()` emits a compact PHY/statistics summary and is exported through `debug.h` when debugfs is enabled.
- `rtw_dbg()` prints `KERN_DEBUG` output when `rtw_debug_mask` contains the requested `enum rtw_debug_mask` bit.

## Control Flow
Debugfs files share a small dispatch layer: `single_open()` binds a `struct rtw_debugfs_priv`, read paths call the stored `cb_read`, and write paths call the stored `cb_write`. The template at the bottom wires each logical file to a callback pair through helper macros such as `rtw_debug_priv_get()` and `rtw_debug_priv_set_and_get()`. Initialization copies this template and registers groups of files for common controls and MAC/BB pages.

Write handlers parse user input, update the private state, and often execute an immediate action. Examples include register writes, RF writes, raw H2C command injection, reserved-page dump selection, fixed-rate changes, coex/EDCCA toggles, firmware crash triggering, and DM capability changes. Read handlers then format current state with `seq_file`, often taking `rtwdev->mutex` before touching hardware or driver state.

## Dependencies
This file includes the driver core, coexistence, security CAM, firmware, PHY, register, power-save, and regulatory headers. Within this subset it directly depends on `debug.h` for masks and prototypes, `fw.h` for reserved-page and H2C helpers, and the HCI register helpers visible through `hci.h` usage in the included driver state.

## Integration Points
The debugfs controls call into firmware functions (`rtw_fw_h2c_cmd_dbg()`, reserved-page dump paths), PHY/RF register accessors, security CAM dumping, coexistence notification state, and power-save/EDCCA state. `rtw_dbg()` is the logging endpoint used by `efuse.c`, `fw.c`, `mac.c`, and `mac80211.c` for masked diagnostics.

## Risks
Most debugfs write paths are privileged but still directly mutate hardware registers, RF registers, firmware command state, and runtime rate-control flags; malformed input can lead to failed operations or surprising device behavior. Several read paths depend on live hardware state and mutex discipline. Debugfs lifetime is also minimal: this file frees `rtwdev->debugfs` but does not remove the directory itself in this implementation, so ownership by surrounding registration code matters.

## Test/Build Signals
Build coverage depends on `CONFIG_RTW88_DEBUGFS` and `CONFIG_RTW88_DEBUG`. Compile signals include matching callback signatures for `file_operations`, availability of all referenced register/firmware helpers, and valid `seq_file` formatting. Runtime signals are successful debugfs file creation, usable register/RF reads, correct masked `rtw_dbg()` output, and absence of lockdep warnings while debugfs callbacks access hardware.
