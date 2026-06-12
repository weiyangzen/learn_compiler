# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_devlink.c

## Purpose
`bnxt_devlink.c` implements devlink support for the bnxt driver. It registers devlink instances and ports, exposes firmware flash/update, reload, health reporter, device information, NVM-backed parameters, remote reset control, and a flash selftest.

## Important APIs/Data Structures
Public entry points are `bnxt_dl_register()`, `bnxt_dl_unregister()`, `bnxt_dl_fw_reporters_create()`, `bnxt_dl_fw_reporters_destroy()`, `bnxt_devlink_health_fw_report()`, `bnxt_dl_health_fw_status_update()`, and `bnxt_dl_health_fw_recovery_done()`.

The file uses `struct bnxt_dl` from `bnxt_devlink.h` as devlink private data, storing a back pointer to `struct bnxt` and runtime remote reset preference. `struct bnxt_fw_health` from `bnxt.h` backs devlink health state and counters.

`bnxt_dl_ops` provides PF devlink operations: info, flash update, reload down/up, selftest, and optionally SR-IOV eswitch mode operations. `bnxt_vf_dl_ops` is present as a VF ops object. `bnxt_dl_fw_reporter_ops` defines the firmware health reporter's diagnose, dump, and recover callbacks.

NVM parameter handling is described by `struct bnxt_dl_nvm_param nvm_params[]`, mapping devlink parameter IDs to NVM offsets, directory type, bit width, and devlink value byte width. `union bnxt_nvm_data` bridges HWRM NVM variable data and devlink parameter values.

## Control Flow
Registration chooses PF or VF devlink ops, allocates devlink private storage, stores `bp`, defaults remote reset to enabled, initializes eswitch mode if SR-IOV is available, registers a physical devlink port for PFs, registers NVM/runtime params, then calls `devlink_register()`. Unregistration reverses this order.

Firmware health reporting diagnoses current firmware state by checking driver reset state, health register reliability, firmware health register value, severity/remedy fields, reset count reliability, and accumulated counters. Dumps allocate a live coredump buffer using `bnxt_get_coredump_length()` and fill it with `bnxt_get_coredump()`. Recovery sets `BNXT_STATE_RECOVER`, triggers firmware reset or exception handling, and reports asynchronous progress with `-EINPROGRESS`.

Reload down handles two actions. Driver reinit stops ULPs, takes RTNL and netdev locks, rejects active SR-IOV config or unregistered netdevs, closes the NIC if running, frees VF reps, unregisters the HWRM driver, clears reservations, and frees context memory. Firmware activation either applies live patches with no reset, or checks hot reset support and permission, marks activation state, and issues graceful firmware reset.

Reload up reinitializes firmware, VF reps, NIC open state, SR-IOV, and PTP PPS for driver reinit. For firmware activation with reset, it waits for activation state to clear or timeout/abort, then reports performed actions, prints device info, and reports link if running.

Info reporting emits serial numbers, board ID, ASIC ID/revision, running and stored firmware/package versions, HWRM API version, optional NCSI/RoCE versions, NVM configuration version, and livepatch versions. Flash update delegates package flashing to ethtool/NVM helper code and reports devlink flash progress strings.

NVM parameter get/set builds HWRM get/set variable requests, maps parameter ID to NVM metadata, handles indexed shared/port/function config spaces, translates values, inverts the GRE version check boolean, validates RoCE capability and MSI-X ranges, and exposes remote device reset as a runtime parameter when firmware supports it.

## Dependencies
This file depends on devlink, PCI, netdev locking, vmalloc, Broadcom HWRM helpers, VF representor support, ethtool flash/NVM helpers, PTP helpers, coredump APIs, and NVM definitions. Many paths are gated by `bp->fw_cap`, `bp->hwrm_spec_code`, `BNXT_PF()`, SR-IOV config, and netdev registration/running state.

## Integration Points
Devlink registration stores `bp->dl` and `bp->dl_port`, tying bnxt device lifetime to devlink lifetime. Health reporting integrates with firmware reset/error paths through `bp->fw_health` and driver state bits. Firmware dump integrates with `bnxt_coredump.c`. Reload integrates with NIC open/close, firmware init, ULP stop/start, VF representor allocation, SR-IOV restoration, and PTP state.

NVM params integrate devlink user configuration with HWRM NVM variables. Flash update and selftest integrate with existing bnxt NVRAM package, VPD read, and VPD write helpers.

## Risks
Reload paths rely on precise lock handoff between `rtnl_lock()` and `netdev_lock()`. The firmware activation wait intentionally drops locks while polling and reacquires them afterward; error paths must avoid leaving locks held or ULPs stopped.

Health diagnosis can convert an unknown firmware error into fatal severity and emit a nested devlink health report while holding and releasing `fw_health->lock` around state updates. Changes must avoid recursive reporting deadlocks.

NVM parameter bit/byte widths and indexed dimensions are firmware ABI details. Wrong offsets, inverted values, or directory index calculations can modify persistent device configuration incorrectly.

Livepatch activation iterates firmware targets and treats installed/removed state differently. Error reporting depends on firmware command-specific `cmd_err` values in the held response.

## Test/Build Signals
Build signals include PF and VF devlink ops, optional SR-IOV eswitch callbacks, and HWRM/NVM helper availability. Runtime validation should cover `devlink dev info`, flash update progress, livepatch activation with `DEVLINK_RELOAD_LIMIT_NO_RESET`, driver reinit reload, firmware activation reload, health diagnose/dump/recover, NVM parameter get/set, remote reset get/set on capable firmware, and flash selftest pass/fail paths.
