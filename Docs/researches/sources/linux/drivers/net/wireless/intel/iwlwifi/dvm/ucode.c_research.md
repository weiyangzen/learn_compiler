# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/ucode.c

## Purpose

This file drives DVM firmware loading, ALIVE notification handling, init-uCode calibration collection, and early runtime configuration sent immediately after firmware becomes alive.

## Important APIs/data structures

- Public firmware lifecycle APIs are `iwl_load_ucode_wait_alive()`, `iwl_run_init_ucode()`, and `iwl_init_alive_start()`.
- Calibration helpers send crystal-frequency and temperature-offset calibration data from NVM.
- `iwl_send_prio_tbl()` and `iwl_send_bt_env()` configure Bluetooth coexistence priority/protection envelope behavior.
- `struct iwl_alive_data` carries ALIVE validity and subtype from the notification wait callback.
- Queue-to-TX-FIFO tables select default or PAN/IPAN queue mappings.

## Control flow

`iwl_run_init_ucode()` registers a wait for calibration notifications, loads init firmware via `iwl_load_ucode_wait_alive()`, sends init-alive calibration configuration, waits for calibration completion, and stops the device regardless of outcome. `iwl_load_ucode_wait_alive()` updates `cur_ucode`, registers an ALIVE wait, starts firmware through the transport, waits up to `UCODE_ALIVE_TIMEOUT`, validates the ALIVE payload, marks firmware loaded, and runs `iwl_alive_notify()`. The ALIVE path notifies the transport, enables AC TX queues, sends WiMAX coexistence disablement, sends XTAL calibration when needed, and replays saved calibration results.

## Dependencies

The file uses transport firmware start/stop/queue APIs, notification wait helpers, calibration helpers from `calib.h`, NVM calibration fields, firmware image metadata, DVM host-command send helpers, and hardware FIFO constants.

## Integration points

Device start and restart flows call these functions before normal runtime commands. Calibration results collected from init uCode are later sent to runtime firmware. Bluetooth coexistence setup integrates with platform/library parameters and must happen before calibration when advanced coexistence is enabled.

## Risks

Firmware type and `ucode_loaded` state are mutated before asynchronous waits complete, so all error paths must restore the old type or remove pending waits. ALIVE validity is firmware-provided and must be checked before queue setup. Init-uCode always stops the device afterward, so callers must not assume transport remains running after calibration collection.

## Test/build signals

Build signals are successful DVM linkage against notification, transport, and calibration APIs. Runtime signals include ALIVE debug logs, populated device error/log table pointers, enabled AC queues after ALIVE, completed calibration notification wait, and clean fallback when no init uCode sections exist.
