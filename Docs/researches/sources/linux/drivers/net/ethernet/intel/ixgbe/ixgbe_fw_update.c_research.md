# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_fw_update.c

## Purpose

This file implements devlink firmware flashing for ixgbe E610 devices using PLDM firmware images. It validates devlink overwrite policy, cancels stale pending updates, acquires the NVM lock, lets the PLDM firmware library parse and dispatch the image, sends component metadata to firmware, erases inactive banks, writes component data in blocks, activates the new banks, and reports progress or errors through devlink and netlink extended ACKs.

## Important APIs/Data Structures

- `struct ixgbe_fwu_priv` wraps `struct pldmfw` with ixgbe-specific state: `adapter`, `extack`, accumulated NVM `activate_flags`, and whether EMP reset activation is available.
- `ixgbe_flash_pldm_image()` is the public devlink flash entry point declared in the matching header.
- `ixgbe_get_pending_updates()` is the public query helper that discovers device capabilities and returns a bitmap of pending NVM, Option ROM, and netlist updates.
- `ixgbe_fwu_ops_e610` connects PLDM parser callbacks to ixgbe handlers: PCI record match, package-data transfer, component-table transfer, component flashing, and finalization.
- Component identifiers are limited to `NVM_COMP_ID_OROM`, `NVM_COMP_ID_NVM`, and `NVM_COMP_ID_NETLIST`, mapped to `fw.undi`, `fw.mgmt`, and `fw.netlist`.
- Activation and preservation flags include `IXGBE_ACI_NVM_ACTIV_SEL_OROM`, `IXGBE_ACI_NVM_ACTIV_SEL_NVM`, `IXGBE_ACI_NVM_ACTIV_SEL_NETLIST`, `IXGBE_ACI_NVM_PRESERVE_ALL`, `IXGBE_ACI_NVM_PRESERVE_SELECTED`, and `IXGBE_ACI_NVM_NO_PRESERVATION`.

## Control Flow

- `ixgbe_flash_pldm_image()` rejects non-E610 hardware, converts `params->overwrite_mask` into an NVM preservation mode, verifies unified update support unless firmware recovery mode prevents capability reads, initializes `ixgbe_fwu_priv`, and reports "Preparing to flash".
- Before flashing, `ixgbe_cancel_pending_update()` reads pending update bits through `ixgbe_get_pending_updates()`. If any exist, it acquires the NVM resource, ORs in `IXGBE_ACI_NVM_REVERT_LAST_ACTIV`, switches banks to cancel the previous pending update, then releases NVM.
- The flash path then acquires the NVM lock and invokes `pldmfw_flash_image()`. The PLDM library drives callbacks in `ixgbe_fwu_ops_e610`.
- `ixgbe_send_package_data()` duplicates package data into mutable memory and sends it with `ixgbe_nvm_set_pkg_data()`.
- `ixgbe_send_component_table()` validates the component identifier, builds `struct ixgbe_aci_cmd_nvm_comp_tbl` including comparison stamp and version string, sends it through `ixgbe_nvm_pass_component_tbl()`, and delegates the firmware response to `ixgbe_check_component_response()`.
- `ixgbe_flash_component()` maps the PLDM component to an NVM module and activation flag, marks that component for later activation, erases the inactive module with `ixgbe_erase_nvm_module()`, then writes data through `ixgbe_write_nvm_module()`.
- `ixgbe_write_nvm_module()` loops over the image in `IXGBE_ACI_MAX_BUFFER_SIZE` chunks, calls `ixgbe_write_one_nvm_block()` for each block, and emits devlink progress updates.
- `ixgbe_finalize_update()` activates all marked banks with `ixgbe_switch_flash_banks()`, records whether EMP reset is disabled, and emits activation guidance when EMP reset is available.

## Dependencies

- Linux framework dependencies: `<linux/crc32.h>`, `<linux/pldmfw.h>`, `<linux/uuid.h>`, devlink flash update APIs, netlink extended ACKs, and kernel allocation helpers.
- ixgbe internal dependencies: `ixgbe.h`, `ixgbe_fw_update.h`, `struct ixgbe_adapter`, `struct ixgbe_hw`, `adapter->devlink`, `adapter->pdev`, `adapter->fw_emp_reset_disabled`, and E610 capability fields.
- Firmware/NVM operations are called through ixgbe helpers such as `ixgbe_nvm_set_pkg_data()`, `ixgbe_nvm_pass_component_tbl()`, `ixgbe_aci_update_nvm()`, `ixgbe_aci_erase_nvm()`, `ixgbe_nvm_write_activate()`, `ixgbe_discover_dev_caps()`, `ixgbe_acquire_nvm()`, and `ixgbe_release_nvm()`.
- PLDM parsing is delegated to `pldmfw_flash_image()` and PCI matching to `pldmfw_op_pci_match_record`.

## Integration Points

- Devlink calls `ixgbe_flash_pldm_image()` with firmware bytes and overwrite parameters.
- Devlink status notifications expose "Preparing to flash", erase status, block flashing progress, failure, completion, cancellation, and activation guidance.
- Netlink `extack` carries precise reasons for unsupported overwrite masks, missing matching PLDM records, firmware component rejection, unsupported components, lock failures, and capability read failures.
- Device capability discovery feeds both pending update reporting and activation-reset behavior.
- The public `ixgbe_get_pending_updates()` helper can be used by other ixgbe devlink or reload paths to decide whether a reload or power-cycle activation is pending.

## Risks

- All NVM-modifying callbacks assume the NVM resource is already acquired. Calling them outside the guarded `ixgbe_flash_pldm_image()` flow would race firmware access.
- Component response handling allows "may be updateable" to continue while setting an extack warning; callers must understand that a nonzero warning message can accompany success.
- `activate_flags` starts with preservation flags and later ORs component activation bits, so bit definitions must remain compatible with `ixgbe_nvm_write_activate()`.
- The erase timeout is hard-coded at 300 seconds because module erase may take minutes; impatient callers or test harnesses may misclassify slow firmware as hung.
- `ixgbe_write_nvm_module()` copies each chunk into a reusable buffer before writing; errors stop the loop and report "Flashing failed", but partial inactive-bank writes rely on later cancellation or overwrite behavior.
- The implementation only supports E610 and only three PLDM component IDs; new component types will fail with `-EOPNOTSUPP` until explicitly mapped.

## Test/Build Signals

- Build signal: this file requires PLDM firmware library support, devlink flash types, and E610 NVM command definitions to be visible through the included ixgbe headers.
- Positive runtime signal: devlink flash should show preparation, erase, flashing progress from `0` to component length, "Flashing done", and final activation guidance when supported.
- Negative runtime signals: extack messages should distinguish unsupported hardware, unsupported overwrite masks, no matching PLDM record, flash lock acquisition failure, component-table transfer failure, firmware rejection, and unified-update incompatibility.
- Capability signal: `ixgbe_get_pending_updates()` should set pending bits when `nvm_update_pending_nvm`, `nvm_update_pending_orom`, or `nvm_update_pending_netlist` are reported by device capabilities.
