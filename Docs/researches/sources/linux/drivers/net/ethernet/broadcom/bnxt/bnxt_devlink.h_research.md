# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_devlink.h

## Purpose
`bnxt_devlink.h` defines the small private devlink state object, inline accessors, NVM parameter metadata constants, and public devlink lifecycle/health declarations for the bnxt driver.

## Important APIs/Data Structures
`struct bnxt_dl` is devlink private storage. It contains `struct bnxt *bp` and a `remote_reset` boolean used by the runtime remote device reset parameter and recovery completion path.

Inline helpers are `bnxt_get_bp_from_dl()`, `bnxt_dl_remote_reload()`, `bnxt_dl_get_remote_reset()`, and `bnxt_dl_set_remote_reset()`. These centralize devlink private-data casting and remote reload/reset bookkeeping.

NVM offset constants describe persistent configuration variables such as MSI-X vector limits, ARI ignore, RDMA capability/support, SR-IOV enablement, GRE version check, and NVM config version. `struct bnxt_dl_nvm_param` describes how a devlink parameter maps to an NVM variable. `enum bnxt_nvm_dir_type` identifies shared, port, and function config spaces. `enum bnxt_dl_version_type` classifies fixed, running, and stored version strings.

Public declarations cover firmware health reporting, health status/recovery updates, firmware reporter creation/destruction, and devlink register/unregister.

## Control Flow
The header contains no standalone runtime flow. Its inline helpers are used by `bnxt_devlink.c` to retrieve the driver private state from devlink callbacks, publish remote reload actions, and keep runtime remote reset state synchronized with firmware configuration.

## Dependencies
The header assumes devlink types and `struct bnxt` are already visible to includers. Its NVM constants are consumed by HWRM NVM variable commands in `bnxt_devlink.c`.

## Integration Points
Every devlink callback in `bnxt_devlink.c` reaches the bnxt device through `bnxt_get_bp_from_dl()`. Firmware reset/recovery code can call `bnxt_dl_remote_reload()` to notify devlink about remote reload actions. Broader driver setup and teardown use `bnxt_dl_register()` and `bnxt_dl_unregister()`.

## Risks
The private data accessors cast `devlink_priv(dl)` directly to `struct bnxt_dl`; this requires devlink allocation to use exactly `sizeof(struct bnxt_dl)`. NVM offsets are persistent firmware ABI values and must not drift from device configuration definitions.

`bnxt_dl_remote_reload()` reports both driver reinit and firmware activation actions. Callers should only use it when those remote actions actually occurred.

## Test/Build Signals
Compile coverage should validate that devlink callers see the declarations and inline helpers. Runtime signals come from successful devlink registration, devlink private-data access in callbacks, remote reset parameter state persistence during recovery, and correct remote reload action notifications.
