# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-trans.c

## Purpose
`iwl-trans.c` implements common transport-layer logic above PCIe-specific operations: allocation, firmware lifecycle state transitions, command validation/sending, TX queue wrappers, memory/register access wrappers, reset escalation, reprobe scheduling, PNVM/reduce-power loading hooks, and PM/LTR queries.

## Important APIs/Data Structures
- Restart tracking uses `struct iwl_trans_dev_restart_data`, global `restart_data_list`, and `restart_data_lock`.
- Public lifecycle APIs include `iwl_trans_alloc()`, `iwl_trans_free()`, `iwl_trans_start_hw()`, `iwl_trans_start_fw()`, `iwl_trans_fw_alive()`, `iwl_trans_stop_device()`, `iwl_trans_op_mode_enter()`, and `iwl_trans_op_mode_leave()`.
- Command/TX APIs include `iwl_trans_send_cmd()`, TX command allocation/free, `iwl_trans_tx()`, reclaim, TXQ enable/disable/alloc/free, wait-empty, and watchdog timer freeze.
- Reset flow uses `iwl_trans_restart_wk()`, `iwl_trans_determine_restart_mode()`, reprobe work, and PCIe reset modes.

## Control Flow
Allocation initializes common state and delayed reset work. Command sending rejects RF-kill, firmware-error, and non-alive states, normalizes command ids for wide headers, delegates to `iwl_trans_pcie_send_hcmd()`, and validates requested responses. Firmware start selects the requested image, clears error state, calls gen1/gen2 PCIe start, and moves to `FW_STARTED`; `iwl_trans_fw_alive()` moves to `FW_ALIVE`. Firmware errors schedule reset work, which dumps through op-mode, checks pending-reset handshakes, honors `fw_restart`, selects an escalation mode, and performs software reset, reprobe, TOP reset, or PCIe reset/backoff.

## Dependencies
The file depends on Linux workqueues/lists/bsearch, iwl firmware command APIs, `iwl-fh.h`, PCIe gen1/gen2 internals, context-info PNVM helpers, op-mode callbacks, and module parameters.

## Integration Points
It is the shared transport facade used by op-mode and utility code while delegating hardware-specific operations to PCIe implementation files. Reset handling coordinates transport state, op-mode dump/reset callbacks, module-level restart policy, and device reprobe.

## Risks
State checks are critical: sending commands or TX while not `FW_ALIVE` returns errors and logs warnings. Reset escalation is timing-sensitive and tracks per-device restart history; incorrect bookkeeping can loop resets, skip needed reprobe, or back off unnecessarily. Stop-device races with pending reset dumps are handled by context flags, so changes can deadlock or duplicate dumps. The command path mutates legacy command ids under wide-header mode.

## Test/Build Signals
Build validates PCIe backend symbols and exported transport APIs. Runtime signals include firmware boot state transitions, successful sync/async commands, TX/reclaim operation, reset/reprobe behavior after injected firmware errors, D3 suspend/resume, PNVM/reduce-power loading, and no `bad state` warnings during normal flows.
