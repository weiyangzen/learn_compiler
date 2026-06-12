# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_hw_comm.c

## Purpose
Implements common firmware management commands for interrupts, function reset, feature negotiation, global attributes, DMA attributes, work queue page size, command queue depth, flush/reset sequencing, BDF reporting, time sync, root context programming, and firmware version retrieval.

## Important APIs/Data Structures
Exports the functions declared in `hinic3_hw_comm.h`, using command structures from `hinic3_hw_intf.h` such as `comm_cmd_cfg_msix_ctrl_reg`, `comm_cmd_func_reset`, `comm_cmd_feature_nego`, `comm_cmd_set_root_ctxt`, and `comm_cmd_get_fw_version`. `struct hinic3_interrupt_info` is the caller-facing interrupt moderation contract.

## Control Flow
Most APIs build a command struct, initialize `mgmt_msg_params`, call `hinic3_send_mbox_to_mgmt()` with `MGMT_MOD_COMM`, and validate transport errors plus firmware status. The flush path first stops CMDQs, disables doorbells, flushes doorbells, notifies firmware of FLR/start flush, waits for PF FLR finish when applicable, re-enables doorbells, and reinitializes CMDQ contexts.

## Dependencies
Depends on mailbox transport, HWIF register status helpers, command queue idle/reinit helpers, Linux time APIs, delay/wait helpers, and common management ABI definitions.

## Integration Points
`hinic3_hwdev.c` uses these APIs throughout base initialization and teardown. `hinic3_irq.c` and `hinic3_eqs.c` configure MSI-X moderation through them. `hinic3_main.c` and ethtool query firmware version or set default features through related commands.

## Risks
Many functions collapse firmware status into generic `-EFAULT`, `-EIO`, or `-EINVAL`, which can obscure root cause. `hinic3_func_rx_tx_flush()` must preserve ordering around doorbells and CMDQ state or packets/completions may race teardown. `get_hw_rx_buf_size_idx()` chooses the largest supported size not exceeding the requested buffer; too-small RX buffers fail.

## Test/Build Signals
Probe success is a broad integration signal because init uses reset, feature negotiation, global attributes, DMA attributes, WQ page size, and CMDQ depth. Teardown/unload and PCI shutdown should exercise flush and API-stop paths. Firmware version should be visible through ethtool.
