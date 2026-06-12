# Research: sources/linux/sound/soc/intel/atom/sst/sst_ipc.c

## Purpose
This file implements SST IPC block management, message posting to the DSP, interrupt acknowledgement, firmware init processing, async message handling, and reply dispatch for Merrifield-style IPC.

## Important APIs/Data Structures
- `sst_create_block()`, `sst_wake_up_block()`, and `sst_free_block()` manage synchronous wait objects on `ctx->block_list`.
- `sst_post_message_mrfld()` writes queued or synchronous IPCs to the mailbox and IPCX register.
- `intel_sst_clear_intr_mrfld()` acknowledges DSP busy interrupts and unmasks further interrupts.
- `process_fw_init()` records firmware version and wakes the firmware-download block.
- `process_fw_async_msg()` handles period elapsed, drain complete, firmware init complete, async errors, and underruns.
- `sst_process_reply_mrfld()` matches replies to waiting blocks or async processing.

## Control Flow
Synchronous commands create a block, post IPC, and wait on `ctx->wait_queue`. The interrupt path queues received messages, and the threaded handler calls `sst_process_reply_mrfld()`. Replies with async driver ID are decoded by `process_fw_async_msg()`; stream period messages map pipe ID to stream ID and call PCM or compress callbacks. Non-async replies wake the matching block by `msg_id` and driver-private ID, copying large reply data when present.

## Dependencies
The file depends on mailbox/header definitions from `sst-mfld-dsp.h`, core state from `sst.h`, platform callback storage in `stream_info`, and shim register helpers from `sst_pvt.c`.

## Integration Points
`sst.c` invokes `sst_process_reply_mrfld()` from the IRQ thread and uses `intel_sst_clear_intr_mrfld()` through `mrfld_ops`. `sst_pvt.c` creates commands that rely on block wakeups here. `sst_stream.c` and `sst_loader.c` depend on the reply/block mechanism for stream allocation and firmware boot.

## Risks
IPC matching depends on private IDs being unique and correctly cleared. Large mailbox payloads are copied based on header-provided sizes; earlier interrupt validation bounds this, but malformed firmware can still affect behavior. Missing blocks are treated as debug for short messages, so real lost replies may be hard to diagnose. Async period callbacks are skipped for streams in `STREAM_INIT`, which can hide late firmware events.

## Test/Build Signals
Runtime signals include successful firmware init completion, period elapsed callbacks, drain callbacks, stream command replies, and no `Busy wait failed`, timeout, invalid async message, or firmware error response logs. Build signal is successful inclusion in `snd-intel-sst-core-y`.
