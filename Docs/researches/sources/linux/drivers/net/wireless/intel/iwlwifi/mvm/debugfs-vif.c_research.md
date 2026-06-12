# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/debugfs-vif.c

## Purpose
This file creates and implements per-VIF and per-link MVM debugfs entries. The entries expose MAC/VIF state and allow controlled debug-time mutation of power-save parameters, beacon-filter settings, low-latency flags, U-APSD diagnostics, RX phyinfo command behavior, quota minimums, and max TXOP.

## Important APIs/Data Structures
- `iwl_mvm_vif_add_debugfs()` creates the per-interface `iwlmvm` debugfs directory and its files.
- `iwl_mvm_vif_dbgfs_add_link()` and `iwl_mvm_vif_dbgfs_rm_link()` create/remove convenience symlinks from the device debugfs directory to per-netdev debugfs.
- `iwl_mvm_link_add_debugfs()` creates a per-link `iwlmvm` directory for non-default link debugfs.
- `iwl_dbgfs_update_pm()` stores debug power overrides in `struct iwl_dbgfs_pm`.
- `iwl_dbgfs_update_bf()` stores beacon-filter overrides in `struct iwl_dbgfs_bf`.
- File operations are generated with `MVM_DEBUGFS_READ_FILE_OPS`, `MVM_DEBUGFS_READ_WRITE_FILE_OPS`, and VIF/link-specific wrappers from `debugfs.h`.

## Control Flow
Per-VIF registration creates an `iwlmvm` directory under the mac80211 VIF debugfs directory. Depending on interface type, power scheme, and beacon-filter eligibility, it adds read/write files such as `pm_params`, `bf_params`, `low_latency`, `low_latency_force`, `uapsd_misbehaving`, `rx_phyinfo`, `quota_min`, and `max_tx_op`, plus read-only files such as `tx_pwr_lmt`, `mac_params`, and `os_device_timediff`.

Write handlers parse bounded text buffers from debugfs, validate numeric ranges, take `mvm->mutex` where firmware or shared state is touched, update the relevant VIF debug state, and call the normal MVM update helper (`iwl_mvm_power_update_mac()`, beacon-filter enable/disable, low-latency update, PHY context change, or quota update). Read handlers format the current driver state into small stack buffers or query helper output.

## Dependencies
- Depends on `mvm.h` for VIF, link, power, beacon-filter, quota, and low-latency state.
- Depends on `debugfs.h` for common read/write wrapper macros.
- Uses mac80211 VIF/link debugfs directories and `wiphy_locked_debugfs_write()` for low-latency updates.
- Uses normal MVM subsystems rather than direct firmware command construction for most updates.

## Integration Points
- Per-VIF debugfs is added from mac80211 debugfs callbacks.
- Power debugfs writes integrate with MVM power command recomputation.
- Beacon-filter writes integrate with beacon-filter enable/disable command paths.
- `rx_phyinfo` writes trigger PHY context updates for all active links on the VIF.
- `quota_min` writes call `iwl_mvm_update_quotas()` and enforce only one non-zero debug quota minimum at a time.

## Risks
- Debugfs writes directly mutate runtime behavior and can override production policy.
- Input parsing is string-prefix based; new parameters must avoid ambiguous prefixes and keep buffer sizes sufficient.
- Some reads format into fixed-size stack buffers and depend on output staying small.
- Per-link debugfs support currently has an empty `iwl_mvm_debugfs_add_link_files()` body, so future link files must handle default versus non-default link directories carefully.
- Low-latency writes combine wiphy locking and `mvm->mutex`, so lock ordering must remain consistent.

## Test/Build Signals
- Build requires `CONFIG_IWLWIFI_DEBUGFS` because `Makefile` only includes this object under that config.
- Runtime signals include presence of per-netdev `iwlmvm` debugfs directories, device-to-netdev symlinks, and successful read/write of each file.
- Useful tests include station and AP VIFs, P2P VIFs, CAM versus non-CAM power scheme, beacon-filter eligible station, MLO links, quota write conflicts, low-latency force/unset transitions, and invalid input range rejection.
