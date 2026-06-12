# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_cmdq.c

## Purpose
`hinic3_cmdq.c` implements the command queue subsystem for the third-generation HiNIC driver. It manages command buffer pools, command WQ creation, WQE construction, doorbells, synchronous direct/detail responses, CEQ completion handling, timeout/force-stop behavior, context programming, reinitialization, and teardown.

## Important APIs/Data Structures
Public APIs include `hinic3_cmdqs_init`, `hinic3_cmdqs_free`, `hinic3_alloc_cmd_buf`, `hinic3_free_cmd_buf`, `hinic3_cmdq_ceq_handler`, `hinic3_cmd_buf_pair_init`, `hinic3_cmd_buf_pair_uninit`, `hinic3_cmdq_direct_resp`, `hinic3_cmdq_detail_resp`, `hinic3_cmdq_flush_sync_cmd`, `hinic3_reinit_cmdq_ctxts`, and `hinic3_cmdq_idle`. Important internal structures are `struct hinic3_cmdqs`, `struct hinic3_cmdq`, `struct hinic3_cmdq_cmd_info`, and WQE structures from `hinic3_cmdq.h`. The file uses `FIELD_PREP`/`FIELD_GET` masks for WQE, control, doorbell, CEQE, and context fields.

## Control Flow
Initialization allocates `hinic3_cmdqs`, creates a DMA pool for 2 KiB command buffers, creates WQs, allocates a doorbell address, initializes per-command info arrays, and programs command queue contexts to firmware through management mailbox. Command submission validates buffer size, waits for queues to be enabled, reserves one WQEBB under `cmdq_lock`, fills command info and WQE, writes the WQE body before header, rings a doorbell, and waits up to `CMDQ_CMD_TIMEOUT`. CEQ handling walks used WQEs, checks completion bits, updates errcode/direct response, completes waiters, clears command buffers, and returns WQEBBs. Timeout logic distinguishes real timeout, fake timeout after firmware completion, and force-stop during flush.

## Dependencies
It depends on Linux bitfield, delay, and DMA pool APIs, plus hinic3 EQ, hardware device/interface, mailbox, WQ, and common SGE helpers. It sends context messages with `hinic3_send_mbox_to_mgmt` and allocates doorbells via hardware interface helpers.

## Integration Points
Management, NIC configuration, mailbox, and hardware setup code use command queue direct/detail response APIs. CEQ code calls `hinic3_cmdq_ceq_handler` for command completions. Reset and chip-present paths use flush/reinit/idle helpers.

## Risks
Synchronization is complex: command info pointers reference stack completions until completion or timeout, so lock-protected clearing and memory barriers are essential. Buffers use refcounts because completion may race with submitter cleanup. Doorbell and WQE header ordering must be preserved. CLA mode aggregation must respect `CMDQ_WQ_CLA_SIZE`. Timeouts leave firmware-owned buffers until completion or force-stop cleanup.

## Test/Build Signals
Signals include successful hinic3 build, command queue context programming, management commands returning direct/detail responses, CEQ completion processing, reset/reinit flows, timeout injection behavior, and clean unload without command buffer leaks.
