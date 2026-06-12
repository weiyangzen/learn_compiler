# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_err.h

## Purpose

`hclge_err.h` defines constants, masks, enum IDs, diagnostic structures, and public function prototypes for HNS3 PF hardware error handling. It is the shared contract between the error implementation and the rest of the PF driver.

## Important APIs/Data Structures

- Public functions include hardware-error interrupt configuration, RAS/MSI-X handling, all-error summary logging, MAC tunnel handling, source detection, and VF queue fault recovery.
- Interrupt descriptor minimums: `HCLGE_MPF_RAS_INT_MIN_BD_NUM`, `HCLGE_PF_RAS_INT_MIN_BD_NUM`, `HCLGE_MPF_MSIX_INT_MIN_BD_NUM`, and `HCLGE_PF_MSIX_INT_MIN_BD_NUM`.
- Register and status masks cover RAS source detection, vector0 MSI-X source detection, common/IGU/PPP/TM/NCSI/MAC/PPU/SSU/RoCEE interrupt enables and masks, and descriptor/register limits.
- `enum hclge_err_int_type` classifies MSI-X and RAS CE/NFE/FE interrupt types.
- `enum hclge_mod_name_list` names NIC and RoCEE modules used by firmware error summaries.
- `enum hclge_err_type_list` names error categories such as FIFO, memory, poison, abnormal interrupt, port, ETS, NCSI, and RoCEE errors.
- `struct hclge_hw_blk` maps a hardware block mask/name to an interrupt configuration callback.
- `struct hclge_hw_error` maps an interrupt bit to a message and reset level.
- `struct hclge_hw_module_id`, `struct hclge_hw_type_id`, `struct hclge_sum_err_info`, `struct hclge_mod_err_info`, and `struct hclge_type_reg_err_info` describe firmware all-error summary parsing.
- `struct hclge_mod_reg_info` and `struct hclge_mod_reg_common_msg` describe extra debug-register queries and formatted register output.

## Control Flow

The header has no direct runtime control flow, but it defines the data used by `hclge_err.c` to follow two major paths: configure/query/clear RAS and MSI-X hardware errors, and parse summarized firmware error records into module/type/register logs. The prototypes expose these flows to initialization, interrupt, reset, and service code.

## Dependencies

The file includes `hclge_main.h`, `hclge_debugfs.h`, and `hnae3.h`. It depends on HNAE3 reset types, PF device definitions, debug command descriptors, PCI error recovery types, and kernel bit macros.

## Integration Points

Driver setup uses `hclge_config_nic_hw_error()` and `hclge_config_rocee_ras_interrupt()` to arm hardware error reporting. Interrupt/error paths use `hclge_find_error_source()`, `hclge_handle_hw_ras_error()`, `hclge_handle_hw_msix_error()`, and `hclge_handle_error_info_log()`. Debug and service paths use `hclge_handle_mac_tnl()` and related status. VF recovery uses `hclge_handle_vf_queue_err_ras()`.

## Risks

The many masks and numeric module/type IDs must match firmware. Adding module IDs or error types in the wrong order can break decoded logs. Public structures that mirror descriptor payloads must remain size- and endian-compatible with command responses. Including `hclge_debugfs.h` couples error handling to debugfs command helpers and their dependencies.

## Test/Build Signals

Compile signals include successful linking of all declared functions from `hclge_err.c` and no enum/mask drift with command definitions. Runtime signals include correct source detection from RAS and vector registers, valid all-error summary parsing, expected reset request bits for known error statuses, and successful VF fault bitmap recovery on devices advertising VF fault support.
