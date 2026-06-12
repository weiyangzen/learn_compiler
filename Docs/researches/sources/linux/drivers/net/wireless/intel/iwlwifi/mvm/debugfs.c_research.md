# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/debugfs.c

## Purpose
This file implements device-wide and station-link MVM debugfs entries for firmware/driver inspection and controlled debug mutation. It exposes thermal/CTDP controls, TX flush, SRAM and firmware memory access, station/rate/stats dumps, power-off overrides, firmware restart/NMI triggers, scan antenna selection, firmware debug configuration, packet/beacon injection, HE sniffer parameters, LTR/RFI configuration, NVM blobs, and link-station A-MSDU overrides.

## Important APIs/Data Structures
- `iwl_mvm_dbgfs_register()` registers the device-wide debugfs tree.
- `iwl_mvm_link_sta_add_debugfs()` registers per-link-station `rs_data` and `amsdu_len` files.
- Common file operations are generated through `MVM_DEBUGFS_*` macros and wrappers from `debugfs.h`.
- Link-station wrappers `_iwl_dbgfs_link_sta_wrap_read()` and `_iwl_dbgfs_link_sta_wrap_write()` resolve `ieee80211_link_sta` to `iwl_mvm_sta`, `iwl_mvm`, and `iwl_mvm_link_sta` under `mvm->mutex`.
- `iwl_dbgfs_mem_ops` implements seekable raw firmware memory access through `LMAC_RD_WR`/`UMAC_RD_WR`.
- Handler groups cover CTDP/thermal, SRAM/memory, station/rate statistics, firmware debug, RX/scan controls, injection, sniffer, LTR/RFI, and NVM blob exposure.

## Control Flow
Registration initializes `drv_stats_lock`, creates debugfs files under `mvm->debugfs_dir`, conditionally adds ACPI, D3, LTR, and PHY integration entries, exposes NVM blobs, and creates a mac80211 symlink. Each debugfs read/write handler receives either `struct iwl_mvm *` or `struct ieee80211_link_sta *` as private data. Most firmware-affecting handlers check firmware state, take `mvm->mutex`, issue a firmware command or read cached state, release the mutex, and then copy formatted output to userspace.

Several handlers are intentionally disruptive: `fw_restart` sends `REPLY_ERROR`, `fw_nmi` forces an NMI, `force_ctkill` enters CT kill, `inject_packet` feeds a hex-decoded RX packet into the RX path, and beacon injection rebuilds AP beacon templates with extra IE bytes. Raw memory reads/writes use file position to select LMAC versus UMAC command and handle alignment at the command boundary.

## Dependencies
- Depends on `mvm.h`, station state, transport IO helpers, firmware debug/error dump helpers, module parameters, and PHY context API definitions.
- Uses Linux debugfs, user-copy, hex decoding, DMI, netdevice RSS key generation, and mac80211 station/VIF state.
- Firmware command availability is gated by firmware running state, command versions, notification versions, capabilities, device family, ACPI config, and `CONFIG_PM_SLEEP`.
- Read/write operations rely on `mvm->mutex`, `drv_stats_lock`, RCU-protected station/VIF pointers, and firmware response SKBs.

## Integration Points
- The MVM debugfs tree is exposed under the iwlwifi device debugfs directory and symlinked into mac80211 wiphy debugfs.
- Link-station debugfs integrates with mac80211 station debugfs callbacks.
- Stats readers request firmware statistics and print cached MVM RX/system/driver counters.
- Firmware debug entries integrate with `iwl_fw_start_dbg_conf()`, monitor buffer clearing, and TLV timepoints.
- Injection entries integrate with RX MQ handling and AP beacon template programming.
- RFI/LTR entries call the normal RFI and LTR firmware configuration paths.

## Risks
- This file exposes powerful debug-only mutation surfaces: firmware reset/NMI, raw memory access, packet injection, beacon modification, and thermal/power overrides.
- Many handlers depend on firmware state and command-version checks; missing checks can return invalid data or send unsupported commands.
- Fixed-size text buffers require careful sizing when adding output fields.
- Raw memory access and packet injection depend on precise length/alignment validation.
- Link-station wrappers dereference per-link station state under mutex; station removal races must continue to return `-ENODEV` safely.

## Test/Build Signals
- Build requires `CONFIG_IWLWIFI_DEBUGFS`.
- Runtime signals include debugfs file presence, read/write return codes, firmware command errors, and expected device behavior after disruptive commands.
- Useful tests include firmware running/not-running states, command-version unsupported paths, CTDP supported/unsupported devices, SRAM range validation, raw memory aligned/unaligned reads and writes, invalid hex input rejection, station add/remove races during link-station reads, AP beacon injection/restore, and D3 debugfs entries under `CONFIG_PM_SLEEP`.
