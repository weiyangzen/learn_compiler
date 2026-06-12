# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_nic_io.c

## Purpose
This file owns the HINIC3 NIC IO lifecycle below the netdev TX/RX queues: service enablement, doorbell and consumer-index resource allocation, SQ/RQ work queue creation, queue-pair binding, firmware queue-context programming, root-context setup, and teardown. It translates driver queue state into the packed L2NIC command formats consumed by HINIC3 hardware.

## Important APIs and Data Structures
Exported entry points are `hinic3_init_nic_io`, `hinic3_free_nic_io`, `hinic3_init_nicio_res`, `hinic3_free_nicio_res`, `hinic3_alloc_qps`, `hinic3_free_qps`, `hinic3_init_qps`, `hinic3_uninit_qps`, `hinic3_init_qp_ctxts`, and `hinic3_free_qp_ctxts`. The private command payloads are `hinic3_qp_ctxt_hdr`, `hinic3_sq_ctxt`, `hinic3_rq_ctxt`, `hinic3_sq_ctxt_block`, `hinic3_rq_ctxt_block`, and `hinic3_clean_queue_ctxt`. Bitfield helper macros encode queue indices, owners, page PFNs, prefetch thresholds, VLAN insertion, interrupt attributes, and CQE lengths.

## Control Flow
`hinic3_init_nic_io` allocates `struct hinic3_nic_io`, marks NIC service in use, initializes the function table, copies RX buffer length, and filters hardware feature capability through the driver mask. `hinic3_init_nicio_res` records maximum queue count, allocates separate SQ/RQ doorbell pages, and allocates a coherent consumer-index table with one 64-byte slot per queue. Queue-pair allocation creates parallel SQ and RQ arrays and calls `hinic3_wq_create` with SQ and RQ WQEBB sizes. `hinic3_init_qps` installs queue pointers, sets SQ CI addresses, clears each CI, and assigns doorbell bases. Context initialization batches at most `HINIC3_Q_CTXT_MAX` queues per command buffer, prepares SQ then RQ contexts, byte-swaps with `hinic3_cmdq_buf_swab32`, and sends `L2NIC_UCODE_CMD_MODIFY_QUEUE_CTX`. `hinic3_init_qp_ctxts` also cleans offload contexts, sets root context, and programs each SQ CI-table entry.

## Dependencies
The file depends on `hinic3_cmdq`, `hinic3_hw_comm`, `hinic3_hw_intf`, `hinic3_hwdev`, `hinic3_hwif`, `hinic3_nic_cfg`, `hinic3_nic_dev`, and `hinic3_wq` facilities. It uses coherent DMA allocation, device logging, little-endian conversion, HINIC3 command queues, management module IDs, and helper APIs such as `hinic3_set_root_ctxt`, `hinic3_set_ci_table`, and `hinic3_clean_root_ctxt`.

## Integration Points
TX and RX queue code consume the `hinic3_io_queue` arrays created here. RSS and netdev setup depend on `q_params.num_qps`, while interrupt/NAPI paths rely on queue MSI-X indexes stored in SQ/RQ structures. Firmware-visible queue context programming must happen after WQs and RX buffers exist and before traffic is enabled.

## Risks
PFN packing, owner-bit initialization, and command-buffer byte swapping are hardware-contract sensitive. `clean_qp_offload_ctxt` returns a boolean-like OR of two `int` results, losing the exact negative errno. `hinic3_free_nicio_res` assumes resource allocation succeeded. The CI table is sized by `max_qps`; mismatches between `max_qps`, active `num_qps`, and MSI-X entries could corrupt queue setup.

## Test/Build Signals
Build coverage comes from compiling the HINIC3 driver with command queue, DMA, and netdev support. Runtime signals include successful queue-context command responses, absence of root-context setup errors, correct TX completion CI updates, RX queue bring-up, and clean teardown without DMA leaks.
