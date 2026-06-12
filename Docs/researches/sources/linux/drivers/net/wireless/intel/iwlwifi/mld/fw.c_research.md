# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/fw.c

## Purpose
This file owns firmware bring-up, shutdown, and initial runtime configuration for the iwlmld op mode. It starts transport hardware, waits for ALIVE and INIT_COMPLETE notifications, loads PNVM data, applies base firmware configuration, and handles firmware error-recovery commands during restart.

## Important APIs/data structures
- `iwl_mld_load_fw()`, `iwl_mld_stop_fw()`, and `iwl_mld_start_fw()` are the public lifecycle entry points declared in `mld.h`.
- `struct iwl_mld_alive_data` stores SKU IDs copied from ALIVE and whether firmware status is OK.
- `iwl_alive_fn()` validates ALIVE notification version and size, extracts error table pointers, SKU IDs, IMR data, firmware versions, and status.
- `iwl_mld_send_recovery_cmd()` sends `FW_ERROR_RECOVERY_CMD`, optionally with `mld->error_recovery_buf`.

## Control flow
Firmware startup runs `iwl_trans_start_hw()`, then `iwl_mld_run_fw_init_sequence()`. That sequence installs a wait for `UCODE_ALIVE_NTFY`, calls `iwl_trans_start_fw()`, loads PNVM with the ALIVE SKU ID, sends `INIT_EXTENDED_CFG_CMD`, sends PHY config, and waits for `INIT_COMPLETE_NOTIF`. `iwl_mld_start_fw()` then calls `iwl_mld_config_fw()` and `iwl_mld_init_mcc()`. Stop aborts notification waits, stops firmware debug collection, stops the transport, cancels async notifications, and clears `fw_status.running`.

## Dependencies
The file depends on firmware APIs for alive, scan, RX, and system commands, transport primitives, PNVM, debug TLVs, PHY, power, MCC, LED, coexistence, regulatory, and thermal helpers. All command submission goes through `hcmd.h`.

## Integration points
`mac80211.c` starts and stops firmware through these APIs. `mld.c` uses `iwl_mld_load_fw()` early to read NVM and later lets mac80211 startup use `iwl_mld_start_fw()`. Recovery integrates with `mld->error_recovery_buf`, `ieee80211_iterate_interfaces()`, and firmware debug/error collection.

## Risks
ALIVE parsing is version and exact-size dependent, so firmware API drift can prevent startup. RSS setup assumes at least two RX queues because queue 0 is skipped. Error recovery frees `error_recovery_buf` after sending, so callers must not reuse it. Most functions require `wiphy` lock ownership, enforced by lockdep.

## Test/build signals
Build coverage should catch struct and command version mismatches. Runtime signals include successful `uCode started`, ALIVE/INIT_COMPLETE waits, valid MCC initialization, no ALIVE timeout register dump, and no recovery response size warnings.
