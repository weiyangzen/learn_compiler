# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_wqe.h

## Purpose
`hinic_hw_wqe.h` defines the binary work queue entry formats and bitfield helpers used by HiNIC command queues, send queues, receive queues, and receive completions. It is the main host/firmware ABI for queue descriptors.

## Important APIs/Data Structures
The file provides bitfield setters/getters for command queue control/header fields, SQ control and task fields, RQ completion status/length/offload fields, VLAN extraction, and RSS type bits. Key structures are `struct hinic_cmdq_wqe`, `struct hinic_sq_wqe`, `struct hinic_rq_wqe`, `struct hinic_rq_cqe`, and the wrapper `struct hinic_hw_wqe`. Constants include `HINIC_SQ_WQE_SIZE`, `HINIC_SQ_WQE_MAX_SIZE`, `HINIC_RQ_WQE_SIZE`, `HINIC_MAX_SQ_BUFDESCS`, `HINIC_MSS_MIN`, and offload enums for L3/L4/tunnel classification.

## Control Flow
There is no executable control flow. Callers fill WQE control/task/buffer descriptor fields, use setters to encode offload intent, and inspect CQE fields after hardware completion. Tx code computes SQ WQE size from the number of SGEs. Rx code decodes CQE status, VLAN, LRO count, packet type, and checksum errors.

## Dependencies
It includes `hinic_common.h`, which supplies shared SGE definitions and helpers. It relies on Linux fixed-width integer types through that include chain.

## Integration Points
`hinic_tx.c` fills `struct hinic_sq_wqe` for DMA-mapped skb fragments and offloads. `hinic_rx.c` consumes `struct hinic_rq_cqe` and prepares `struct hinic_rq_wqe`. `hinic_hw_wq.c` uses `struct hinic_hw_wqe` as the generic WQ element type. Command queue code uses the command WQE structures for management operations.

## Risks
The most important risk is ABI mismatch: bit positions, field widths, descriptor sizes, and endian assumptions must match hardware. `HINIC_SQ_WQE_SIZE(nr_sges)` must not exceed `HINIC_SQ_WQE_MAX_SIZE`, and callers must cap SGEs to `HINIC_MAX_SQ_BUFDESCS`. Offload bitfields also have semantic constraints, such as payload offset and MSS minimums enforced in Tx.

## Test/Build Signals
Compilation catches structure name and macro use errors. Runtime signals include successful command completion, correct checksum/VLAN/TSO behavior, valid Rx LRO accounting, and no malformed descriptor errors under traffic with fragmented, tunneled, VLAN-tagged, and GSO packets.
