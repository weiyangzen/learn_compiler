# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_fw_update.c

## Purpose
`ice_fw_update.c` implements devlink firmware flashing for the Intel ICE driver. It parses PLDM firmware images, validates that the image record matches the PCI device, sends PLDM package/component metadata to firmware, erases and writes inactive NVM banks, activates the newly written banks, reports reset requirements to devlink, and exposes helpers for pending-update checks and individual NVM block writes.

## Important APIs/Data Structures
- `struct ice_fwu_priv` wraps `struct pldmfw` with ICE-specific state: `pf`, `extack`, activation flags, reset level, and EMP reset availability.
- `ice_devlink_flash_update()` is the devlink entry point. It maps devlink overwrite flags to NVM preservation policy, checks unified-update support, selects PLDM ops, cancels existing pending updates, acquires the NVM write lock, and calls `pldmfw_flash_image()`.
- `ice_get_pending_updates()` reads fresh device capabilities with `ice_discover_dev_caps()` and returns activation flags for pending NVM/OROM/netlist banks.
- `ice_write_one_nvm_block()` writes a block through `ice_aq_update_nvm()`, waits for the `ice_aqc_opc_nvm_write` event, validates module/offset/retval, and records reset level for the last NVM-bank write.
- PLDM operation callbacks include `ice_send_package_data()`, `ice_send_component_table()`, `ice_flash_component()`, and `ice_finalize_update()`.
- Component identifiers are mapped to ICE flash modules and devlink component names: `NVM_COMP_ID_NVM` to `fw.mgmt`, `NVM_COMP_ID_OROM` to `fw.undi`, and `NVM_COMP_ID_NETLIST` to `fw.netlist`.

## Control Flow
1. `ice_devlink_flash_update()` validates overwrite mask and firmware capability, initializes `ice_fwu_priv`, selects E810 or E822 PLDM match ops, and notifies devlink that flashing is preparing.
2. Existing pending updates are canceled with `ice_cancel_pending_update()`, which calls `ice_get_pending_updates()` and may issue `ICE_AQC_NVM_REVERT_LAST_ACTIV` through `ice_switch_flash_banks()`.
3. The NVM resource is acquired with `ice_acquire_nvm(ICE_RES_WRITE)`.
4. `pldmfw_flash_image()` drives the callbacks. Package data is forwarded with `ice_nvm_set_pkg_data()`. Component tables are built as `struct ice_aqc_nvm_comp_tbl`, passed via `ice_nvm_pass_component_tbl()`, and checked with `ice_check_component_response()`.
5. For each accepted component, `ice_flash_component()` maps the component to an NVM module, marks the activation flag, erases the inactive bank with `ice_erase_nvm_module()`, and writes the image in `ICE_AQ_MAX_BUF_LEN` chunks with `ice_write_nvm_module()`.
6. `ice_finalize_update()` calls `ice_switch_flash_banks()`, adjusts reset advice if EMP reset is unavailable, notifies devlink how to activate the firmware, and updates `pf->fw_emp_reset_disabled`.
7. The NVM resource is released before returning.

## Dependencies
- Linux devlink flash update and netlink extack reporting.
- Linux PLDM firmware library (`linux/pldmfw.h`) and PLDM record/component types.
- ICE AdminQ/NVM operations: `ice_nvm_set_pkg_data()`, `ice_nvm_pass_component_tbl()`, `ice_aq_update_nvm()`, `ice_aq_erase_nvm()`, `ice_nvm_write_activate()`, `ice_aq_wait_for_event()`, `ice_acquire_nvm()`, and `ice_release_nvm()`.
- PCI IDs and device matching through PLDM descriptors, including custom E822 generic-device matching in `ice_op_pci_match_record()`.
- Firmware capability fields in `hw->dev_caps.common_cap`, especially unified update, reset-level reporting, reset restrictions, and pending update flags.

## Integration Points
- Called from ICE devlink ops through `ice_devlink_flash_update()`.
- `ice_get_pending_updates()` and `ice_write_one_nvm_block()` are exported through `ice_fw_update.h` for other ICE code paths.
- Uses devlink status notifications for user-visible erase/write/activation progress.
- Integrates with firmware recovery mode: partial component checks can pass in recovery mode, and unified-update support is bypassed when recovery mode is active.
- Updates `pf->fw_emp_reset_disabled`, which affects later devlink reload/reset behavior.

## Risks
- NVM resource locking is critical. The AdminQ commands in this file assume the caller holds the NVM write resource except for explicit pending-update discovery.
- Event completion validation must match module and offset; stale or unexpected AdminQ events are treated as firmware response failures.
- Erase timeout is intentionally long (`300` seconds); shortening it can break valid slow firmware erase flows.
- Reset-level reporting depends on firmware capabilities. Old firmware falls back to power-cycle requirements, while reset-restricted firmware can upgrade an EMP requirement to a reboot requirement.
- Component filtering currently allows only single-component `fw.mgmt`; other specific component requests return `-EOPNOTSUPP`.
- PLDM record matching for E822 accepts `ICE_DEV_ID_E822_SI_DFLT`, so device-match changes can affect which image records are accepted.

## Test/Build Signals
- Compile coverage depends on ICE devlink, PLDM firmware, AdminQ, and NVM symbols being available.
- Functional validation requires hardware or firmware simulation: successful PLDM image match, package data transfer, component-table acceptance, erase/write completion events, and bank activation.
- Negative-path signals include extack messages for unsupported overwrite masks, no matching PLDM record, unsupported unified update, NVM lock failure, AdminQ failures, event timeouts, component downgrade/security rejection, and unexpected firmware completion data.
