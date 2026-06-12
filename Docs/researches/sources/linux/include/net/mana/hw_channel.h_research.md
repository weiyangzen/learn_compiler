# Research: sources/linux/include/net/mana/hw_channel.h

## Purpose
This header defines MANA's hardware communication channel (HWC), the request/response path used to exchange control messages with firmware after shared-memory bootstrap.

## Important APIs and Data Structures
Important structures include `union hwc_init_eq_id_db`, `union hwc_init_type_data`, and `union hwc_init_soc_service_type` for initialization EQE payloads; `struct hwc_rx_oob` and `struct hwc_tx_oob` for control-message metadata; `struct hwc_work_request`, `struct hwc_dma_buf`, `struct hwc_cq`, `struct hwc_wq`, `struct hwc_caller_ctx`, and `struct hw_channel_context`. Public APIs are `mana_hwc_create_channel()`, `mana_hwc_destroy_channel()`, and `mana_hwc_send_request()`.

## Control Flow
The channel is created from a `gdma_context`, receives bootstrap data through EQ/shared-memory events, allocates request/response DMA buffers, posts work requests, tracks callers by message ID, and completes callers when responses arrive on the RX path. Destroy reverses queue and buffer setup. Requests honor maximum request/response sizes and a wait-resource timeout.

## Dependencies
It depends on GDMA queues and commands, Linux completions, mutexes, bitmaps, DMA buffers, and HWC constants. The header includes only declarations but its data model assumes the GDMA layer from `gdma.h`.

## Integration Points
HWC is the control-plane transport used by `gdma.h` and `mana.h` command helpers. Device configuration, vPort setup, queue object creation, stats queries, and firmware events all rely on this channel once bootstrap finishes.

## Risks
Caller-context allocation, response matching, timeout handling, and HWC reset/reconfiguration are sensitive. Request or response sizes above the defined 4 KiB limits must be rejected, and hardware OOB fields must remain ABI-compatible.

## Test and Build Signals
Build signals come from MANA driver compilation. Runtime signals include channel creation, successful synchronous `mana_hwc_send_request()` calls, timeout recovery behavior, and clean channel destruction during remove or suspend.
