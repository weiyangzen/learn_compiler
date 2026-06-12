# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_83xx_init.c

## Purpose

This file owns the 83xx/84xx adapter initialization and recovery path for the qlcnic driver. It sets up inter-driver communication (IDC), polls shared firmware/device state, performs firmware reset and reload sequences, interprets reset templates read from flash, initializes operating mode, DCB, mailbox interrupts, and handles PCI AER recovery entry points.

## Important APIs/Data Structures

- `qlcnic_83xx_init()` is the main initialization entry: it initializes rings and mailbox work, handles SR-IOV VF early initialization, reads flash metadata, validates hardware health, initializes IDC, sets interrupts/mailbox interrupts, enables DCB, configures opmode, runs the selected driver init routine, and starts IDC polling.
- `qlcnic_83xx_idc_init()`, `qlcnic_83xx_idc_exit()`, `qlcnic_83xx_idc_poll_dev_state()`, and `qlcnic_83xx_idc_request_reset()` manage the shared IDC protocol around `QLC_83XX_IDC_DEV_*` states.
- `struct qlc_83xx_reset_hdr`, `struct qlc_83xx_entry_hdr`, `struct qlc_83xx_poll`, `struct qlc_83xx_rmw`, `struct qlc_83xx_entry`, and `struct qlc_83xx_quad_entry` describe the reset-template bytecode stored in flash.
- `qlcnic_83xx_restart_hw()` stops hardware, optionally dumps firmware state, initializes hardware, copies the bootloader, optionally runs POST, selects flash or host firmware image, restarts hardware, and validates command PEG/heartbeat status.
- Public helpers include `qlcnic_set_vxlan_port()`, `qlcnic_set_vxlan_parsing()`, `qlcnic_83xx_configure_opmode()`, `qlcnic_83xx_aer_stop_poll_work()`, `qlcnic_83xx_aer_reset()`, and `qlcnic_83xx_aer_start_poll_work()`.

## Control Flow

- Initialization starts in `qlcnic_83xx_init()`. It chooses optional POST mode from `qlcnic_load_fw_file`, initializes default ring counts, creates mailbox work, handles SR-IOV VF if applicable, reads flash descriptor/manufacturer data, checks firmware health, allocates firmware-info state, initializes IDC and interrupts, enables DCB, initializes NIC firmware, chooses default/vNIC/SR-IOV opmode, invokes `adapter->nic_ops->init_driver`, then schedules IDC polling.
- IDC polling reads `QLC_83XX_IDC_DEV_STATE`, validates the transition, and dispatches to handlers for ready, need-reset, need-quiesce, failed, init, and quiescent states. Ready-state processing handles one-time ready entry, over-temperature panic, firmware heartbeat failure, graceful reset requests, dump collection, transmit soft reset, and quiesce requests.
- Reset recovery enters NEED_RESET, marks mailbox not ready, disables vNIC mode when needed, waits for diagnostic completion, ACKs reset, detaches the driver, waits for all present functions to ACK, then moves to INIT. The reset owner restarts hardware and transitions to READY or FAILED.
- Reset templates are loaded by `qlcnic_83xx_get_reset_instruction_template()`, checksummed, and split into stop/start/init offsets. `qlcnic_83xx_exec_template_cmd()` walks entries and dispatches opcodes for register write lists, read/write lists, polling, poll/write, read-modify-write, pause, sequence end, template end, and poll/read capture.
- Firmware reload copies the bootloader from flash into memory, optionally copies a host firmware image with endian conversion, optionally runs POST firmware and polls its signature, then boots regular flash or file firmware and checks command PEG and heartbeat.

## Dependencies

- Includes `qlcnic_sriov.h`, `qlcnic.h`, and `qlcnic_hw.h`.
- Relies on qlcnic register access helpers such as `QLCRDX`, `QLCWRX`, `QLCRD32`, `QLCWR32`, `QLC_SHARED_REG_RD32`, `QLC_SHARED_REG_WR32`, `qlcnic_ind_rd`, and `qlcnic_ind_wr`.
- Uses firmware/file APIs `request_firmware()` and `release_firmware()`, DMA/VM allocation helpers, delayed work, device logging, jiffies, and kernel sleep primitives.
- Calls neighboring driver facilities for mailbox setup, SR-IOV reset/reinit, DCB info refresh, NIC initialization, interrupt setup/teardown, minidump/firmware dump, flash reads, memory writes, link/offload setup, and netdev detach/attach.

## Integration Points

- `adapter->nic_ops->init_driver` and `ahw->idc.state_entry` are assigned here based on default or vNIC mode and later used by IDC ready-state processing.
- VNIC integration occurs through `qlcnic_83xx_config_vnic_opmode()`, `qlcnic_83xx_disable_vnic_mode()`, and IDC wait logic for privileged functions.
- DCB is enabled during init and refreshed during reattach through `qlcnic_dcb_enable()` and `qlcnic_dcb_get_info()`.
- PCI AER flows stop polling, detach resources, restart hardware if this function owns reset, invoke IDC state entry, and then restart polling.
- VXLAN configuration surfaces as firmware mailbox commands for UDP destination port and ingress encapsulation parsing.

## Risks

- IDC state transitions coordinate multiple PCI functions through shared registers; stale presence bits, missed ACKs, or lock failures can cause failed-state transitions or prolonged reset waits.
- The reset-template interpreter trusts flash-provided sizes, counts, offsets, and opcodes after checksum validation. Incorrect pointer movement or bad template metadata can misprogram registers during reset.
- Firmware reload paths combine host firmware files, flash fallback, POST firmware, bootloader copying, and reset-template execution, so failure handling must preserve a recoverable state.
- Several paths disable mailbox readiness, detach the netdev, and tear down interrupts. Missing a reattach or interrupt re-enable can leave an initialized device unusable.
- `qlcnic_83xx_idc_need_quiesce_state()` and `qlcnic_83xx_idc_quiesce_state()` are placeholders, so quiesce handling is intentionally incomplete in this file.

## Test/Build Signals

- Build signal: this file depends on 83xx-specific symbols, firmware names, mailbox commands, DCB helpers, and SR-IOV helpers compiling consistently with `qlcnic.h`, `qlcnic_hw.h`, and `qlcnic_sriov.h`.
- Runtime init signal: logs for HAL version, IDC state history, firmware health checks, mailbox interrupt setup, DCB capability fetch, and vNIC/default mode selection show the happy path.
- Recovery signal: forced reset or firmware dump requests should move through NEED_RESET, INIT, and READY, with all functions ACKing or timed-out functions removed from the presence mask.
- Firmware-load signal: when `qlcnic_load_fw_file` requests file boot or POST, request-firmware success/failure, POST signatures, and boot-from-file/flash register writes indicate which path executed.
- Failure signal: heartbeat timeouts, command PEG timeout, template checksum failure, reset-template timeout errors, fan-failure fatal codes, and transition to FAILED are the key diagnostics.
