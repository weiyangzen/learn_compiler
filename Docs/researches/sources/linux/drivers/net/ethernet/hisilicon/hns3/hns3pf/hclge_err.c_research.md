# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_err.c

## Purpose

`hclge_err.c` implements HNS3 PF hardware error configuration, detection, logging, clearing, and reset-request escalation. It covers common HNS blocks, RAS non-fatal events, MSI-X-reported hardware errors, RoCEE RAS errors, MAC tunnel interrupt logging, summarized firmware error-info logs, and VF queue fault recovery.

## Important APIs/Data Structures

- Public configuration/handling functions: `hclge_config_mac_tnl_int()`, `hclge_config_nic_hw_error()`, `hclge_config_rocee_ras_interrupt()`, `hclge_handle_hw_ras_error()`, `hclge_handle_hw_msix_error()`, `hclge_handle_all_hns_hw_errors()`, `hclge_find_error_source()`, `hclge_handle_occurred_error()`, `hclge_handle_error_info_log()`, `hclge_handle_mac_tnl()`, and `hclge_handle_vf_queue_err_ras()`.
- Error decode tables: many `static const struct hclge_hw_error` arrays map interrupt bits to messages and reset levels for IMP, CMDQ, TQP, MSI-X SRAM, IGU/EGU, NCSI, PPP, TM/QCN, MAC AFIFO/TNL, PPU, SSU, and RoCEE overflow conditions.
- Module/type decode tables: `hclge_hw_module_id_st[]` and `hclge_hw_type_id_st[]` turn summarized firmware module/type IDs into readable logs and identify VF-caused error categories.
- Register query metadata: `hclge_mod_reg_info` arrays and `hclge_ssu_reg_common_msg[]` drive extra DFX register logging for selected modules.
- Hardware block configuration table: `hw_blk[]` maps block names to interrupt enable/disable functions.

## Control Flow

Error interrupt configuration starts in `hclge_config_nic_hw_error()`. It toggles the vector0 all-MSI-X hardware-error bit and iterates `hw_blk[]`, calling block-specific functions that build firmware descriptors and enable or mask error bits for IGU/EGU, PPP, SSU, PPU, TM, common, and MAC blocks.

RAS handling starts in `hclge_handle_hw_ras_error()`. It rejects events before service init, reads `HCLGE_RAS_PF_OTHER_INT_STS_REG`, clears the aggregate reset request bitmap when relevant sources are present, and routes HNS non-fatal RAS errors to `hclge_handle_all_ras_errors()`. That helper queries firmware-reported BD counts, allocates descriptors, handles MPF and PF RAS paths separately, logs each status bit through `hclge_log_error()`, sets reset bits on `ae_dev->hw_err_reset_req`, and clears hardware status by reusing descriptors as write commands. RoCEE RAS handling logs AXI/ECC/overflow details and returns a reset level.

MSI-X hardware-error handling starts in `hclge_handle_hw_msix_error()`, which verifies service init and calls `hclge_handle_all_hw_msix_error()`. That path queries BD counts, handles MPF MSI-X status, handles PF MSI-X status, clears both groups, logs MAC/SSU/PPP/PPU conditions, treats `over_8bd_no_fe` specially by querying the offending VF/queue, and records MAC tunnel status through `hclge_handle_mac_tnl()`.

`hclge_handle_error_info_log()` queries the firmware-provided all-error summary, converts descriptor data from little-endian, walks summary/module/type/register records, logs readable module/type names, optionally queries extra DFX registers, and sets reset requests including VF exceptional reset when firmware indicates a VF-caused category. `hclge_handle_vf_queue_err_ras()` consumes that VF reset request by querying a VF bitmap, resetting TQPs, informing affected VFs, and clearing global reset requests when recovery was VF-local.

## Dependencies

The file includes `linux/sched/clock.h` and `hclge_err.h`. It depends on firmware command descriptors and opcodes, `hclge_cmd_send()`/`hclge_comm_cmd_send()`, PF register accessors, HNAE3 reset levels and capability helpers, PCI error recovery result enums, `hclge_dbg_cmd_send()` for DFX queries, VF reset/inform helpers, hardware error reporting, kfifo, endian conversion, and dynamic allocation.

## Integration Points

The code integrates with PCI RAS/error recovery through `pci_ers_result_t`, with the HNAE3 reset framework through `ae_dev->hw_err_reset_req`, with PF initialization by clearing stale MSI-X/RAS status, with debugfs through MAC tunnel logs and shared DFX command helpers, with RoCEE support through conditional RAS configuration and logging, and with VF management through VF bitmap recovery and `hclge_inform_*` reset notifications.

## Risks

The biggest risk is descriptor layout drift: status offsets in MPF/PF RAS and MSI-X handlers are hard-coded to descriptor positions. Firmware-reported BD counts are validated against minimums but later handlers still assume particular offsets exist. Reset-level escalation is table-driven, so incorrect table entries can under-reset or over-reset hardware. Some paths continue after failed diagnostic queries, which improves logging resilience but can hide partial data. VF-caused error handling must avoid clearing higher-level reset requests incorrectly. MAC tunnel debug logging drains through debugfs and can drop records if the FIFO fills.

## Test/Build Signals

Build signals include successful compilation against current opcode, descriptor, reset-level, and capability definitions. Runtime signals include successful enable/disable of all error interrupt blocks, correct handling of init-time stale errors, RAS paths returning `PCI_ERS_RESULT_NEED_RESET` only when reset bits are set, MSI-X paths producing reset requests and clearing status, RoCEE RAS logging on supported devices, MAC tunnel status appearing in debugfs, and VF queue fault recovery resetting only affected VFs when supported.
