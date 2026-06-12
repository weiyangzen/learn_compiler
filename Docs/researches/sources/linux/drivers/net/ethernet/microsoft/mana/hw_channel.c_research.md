# Research: sources/linux/drivers/net/ethernet/microsoft/mana/hw_channel.c

## Purpose
This file implements the MANA hardware channel, the command/response transport used by GDMA code to communicate with the device. It builds HWC EQ/CQ/SQ/RQ queues, posts receive buffers, sends firmware commands, handles completions and initialization events, tracks in-flight messages, and tears the channel down.

## Important APIs/data structures
The externally used APIs are `mana_hwc_create_channel`, `mana_hwc_destroy_channel`, and `mana_hwc_send_request`. Internal state centers on `struct hw_channel_context`, `struct hwc_wq`, `struct hwc_cq`, `struct hwc_dma_buf`, `struct hwc_work_request`, and `struct hwc_caller_ctx`.

The in-flight message allocator combines a semaphore and `struct gdma_resource` bitmap. DMA message buffers are allocated as page-aligned coherent memory through GDMA helpers. Queue creation uses `struct gdma_queue_spec` and GDMA queue helpers from `gdma_main.c`. Responses are validated with `mana_hwc_verify_resp_msg` before being copied to the caller output buffer.

## Control flow
Channel creation allocates `hw_channel_context`, initializes a bootstrap HWC device ID, creates initial queues, establishes the channel through shared-memory setup, waits for HWC initialization EQEs, allocates the CQ table, posts receive WQEs, initializes caller contexts, and tests the EQ.

Initialization events are received through `mana_hwc_init_event_handler`. They provide EQ ID, doorbell ID, CQ/RQ/SQ IDs, maximum queue depth, maximum request/response sizes, CQ limits, PDID, GPA memory key, and PF destination queue IDs. The same handler also processes reconfiguration events such as HWC timeout changes and link connect/disconnect notifications, plus SOC service events for RDMA suspend/resume.

Send flow in `mana_hwc_send_request` reserves a message ID, copies the request into the TX DMA buffer, stamps the HWC message ID, chooses PF destination virtual queues when needed, posts a TX WQE, waits for the matching completion, interprets response status, and releases the message ID. RX completion flow finds the RX work request from the CQ's WQE offset and SGE address, reads the response message ID once, validates bounds, reposts the RX WQE before completing the waiting caller, and signals the caller context completion.

## Dependencies
The file depends on GDMA queue posting, CQ polling, ring doorbells, DMA allocation, resource bitmaps, and EQ testing from the GDMA core. It depends on shared-memory channel setup/teardown, MANA Ethernet link-change state, and RDMA service event hooks. It also uses completions, semaphores, spinlocks, coherent DMA memory, and vmalloc cleanup.

## Integration points
`gdma_main.c` creates and destroys the HWC during GDMA setup/cleanup and routes all GDMA command requests through `mana_hwc_send_request`. HWC completion callbacks are wired into GDMA EQ/CQ processing. Link-change and RDMA service events cross from HWC event handling into the Ethernet and RDMA sides of the driver.

## Risks
Message ID allocation assumes the semaphore and bitmap remain consistent; leaks can deadlock future sends. Response handling is security-sensitive because DMA buffers may be host-modifiable, and the code intentionally reads `hwc_msg_id` once to avoid a time-of-check/time-of-use problem. Timeout handling reduces `hwc_timeout` after a failed command, which changes later behavior. Queue-depth and max-message-size values are provided by initialization events, so missing or malformed events can produce protocol errors. RX WQEs must be reposted before completion to avoid no-WQE receive failures.

## Test/build signals
Build signals are successful linkage with GDMA and shared-memory helpers. Runtime signals include successful HWC initialization event sequence, valid queue IDs and memory keys, successful EQ test, command responses arriving with matching message IDs, clean timeout behavior, and teardown that frees WQs, CQ, caller contexts, resource maps, and `gc->cq_table`.
