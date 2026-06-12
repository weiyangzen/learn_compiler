# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_83xx_vnic.c

## Purpose

This file implements 83xx virtual NIC, or vNIC/NPAR, operating-mode selection and per-role initialization. It decides whether the current PCI function is management, privileged, or non-privileged, wires the correct init and IDC entry functions, toggles global vNIC state, and enables eSwitch behavior when firmware reports the capability.

## Important APIs/Data Structures

- `qlcnic_83xx_config_vnic_opmode()` reads `QLC_83XX_DRV_OP_MODE`, determines function privilege with `QLC_83XX_GET_FUNC_PRIVILEGE`, assigns `ahw->op_mode`, selects `ahw->idc.state_entry`, and sets `adapter->nic_ops->init_driver`.
- `qlcnic_83xx_set_vnic_opmode()` marks the current function as `QLCNIC_MGMT_FUNC` in the shared opmode register.
- `qlcnic_83xx_disable_vnic_mode()` and the internal `qlcnic_83xx_enable_vnic_mode()` write `QLC_83XX_VNIC_STATE` as operational or non-operational while optionally taking the 83xx driver lock.
- `qlcnic_83xx_check_vnic_state()` waits for `QLCNIC_DEV_NPAR_OPER` with `idc->vnic_wait_limit`.
- `qlcnic_83xx_set_port_eswitch_status()` queries `struct qlcnic_info` for a function and marks the corresponding `adapter->eswitch[port_id]` enabled.

## Control Flow

- Management-function initialization fetches the minidump template, initializes PCI partition information on first adapter initialization, logs active NPAR entries, writes management opmode, applies default offload settings, or resets NPAR config on reinitialization. It then fetches port info, sets vNIC descriptor limits, enables MSI-X according to the module setting, marks the adapter initialized, and enables vNIC mode.
- Privileged-function initialization waits for vNIC readiness through its IDC entry path, fetches minidump and port information, configures descriptor limits, enables MSI-X support, and marks the adapter initialized.
- Non-privileged-function initialization gets firmware version, applies eSwitch port configuration, fetches port information, configures descriptors, enables MSI-X support, and marks the adapter initialized.
- Descriptor sizing is role-agnostic once the port type is known: 10G ports use VF receive descriptor limits and 10G jumbo limits, while 1G ports use 1G descriptor limits. TX descriptors and max RDS rings are set to shared defaults.
- After privilege selection, eSwitch capability controls `QLCNIC_ESWITCH_ENABLED` and receive MAC-learning behavior.

## Dependencies

- Includes `qlcnic.h` and `qlcnic_hw.h`.
- Uses shared hardware context fields such as `ahw->pci_func`, `ahw->op_mode`, `ahw->idc`, `ahw->capabilities`, `ahw->port_type`, and `ahw->fw_hal_version`.
- Calls adjacent driver functions for minidump template retrieval, PCI/NPAR info setup, default offload setup, NPAR reset, port info retrieval, firmware version retrieval, eSwitch port configuration, NIC info query, function-number discovery, and 83xx lock/unlock.
- Relies on macros/constants for vNIC opmode, vNIC state, eSwitch capability, port types, ring sizing, and adapter flags.

## Integration Points

- `qlcnic_83xx_configure_opmode()` in the 83xx init path calls `qlcnic_83xx_config_vnic_opmode()` when NIC info reports eSwitch capability.
- IDC uses `qlcnic_83xx_idc_ready_state_entry()` for management/non-privileged functions and `qlcnic_83xx_idc_vnic_pf_entry()` for privileged functions that must wait for management to enable vNIC mode.
- Management mode configures other vNICs and eSwitch state through NPAR data and default offload settings.
- Non-privileged mode depends on eSwitch port configuration before normal port initialization.

## Risks

- Shared-register updates require the 83xx driver lock; lock failures return `-EBUSY`, and unprotected callers must pass `lock = 0` only when already serialized.
- Privilege derivation falls back to management mode when `QLC_83XX_DRV_OP_MODE` is still default, so unexpected register values can route initialization into the wrong role or fail with `-EIO`.
- `qlcnic_83xx_check_vnic_state()` waits in one-second intervals and consumes a finite wait limit; slow management initialization can cause privileged function failure.
- Descriptor limits differ from default-mode 83xx initialization. Using the wrong path risks queue sizing that does not match firmware's vNIC resources.
- eSwitch status depends on firmware-reported capabilities from `qlcnic_get_nic_info()`; stale or failed NIC info queries leave the switch disabled.

## Test/Build Signals

- Build signal: this file requires role constants, descriptor constants, eSwitch flags, and 83xx IDC entry functions to be declared by the surrounding driver headers.
- Runtime management signal: logs should show NPAR function data, maximum/active function counts, HAL version, and "Management function".
- Runtime privileged/non-privileged signal: logs should show HAL version with "Privileged function" or "Virtual function" after vNIC mode is operational.
- Failure signal: "Invalid Virtual NIC opmode" or "vNIC mode not operational, state check timed out" indicates opmode selection or management-readiness problems.
