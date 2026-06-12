# Research: sources/linux/sound/soc/intel/atom/sst/sst_pvt.c

## Purpose
This file provides private SST utility functions for shim register access, firmware state setting, IPC message/block creation, synchronous message posting, runtime PM put, header filling, private ID allocation, stream lookup, IMR address relocation, and dispatch queue posting.

## Important APIs/Data Structures
- Register helpers: `sst_shim_write()`, `sst_shim_read()`, `sst_shim_write64()`, `sst_shim_read64()`, and `sst_reg_read64()`.
- Wait/message helpers: `sst_wait_timeout()`, `sst_create_ipc_msg()`, `sst_create_block_and_ipc_msg()`, and `sst_prepare_and_post_msg()`.
- Stream helpers: `sst_clean_stream()`, `sst_validate_strid()`, `get_stream_info()`, and `get_stream_id_mrfld()`.
- IPC formatting helpers: `sst_fill_header_mrfld()` and `sst_fill_header_dsp()`.
- ID/queue helpers: `sst_assign_pvt_id()` and `sst_add_to_dispatch_list_and_post()`.

## Control Flow
Higher-level code calls `sst_prepare_and_post_msg()` to allocate a private ID, optionally allocate a wait block, fill an IPC header and DSP header, copy mailbox payload, post synchronously or enqueue for async posting, wait for response if required, copy response data, free the block, and clear the private ID bit. `sst_wait_timeout()` waits on the shared wait queue and moves the firmware state to reset on timeout. Dispatch queue posting appends the message under `ipc_spin_lock` and asks the ops layer to post the next message.

## Dependencies
The file depends on Linux PM runtime, wait queues, bit operations, I/O memory helpers, `sst.h`, and `sst-mfld-platform.h`. It relies on `sst_ipc.c` for block wakeups and actual hardware posting.

## Integration Points
`sst_stream.c`, `sst_loader.c`, `sst_ipc.c`, and `sst.c` use these helpers. Controls and platform code indirectly use them through the `send_byte_stream` and stream operation paths.

## Risks
Private ID allocation uses a bitset in `volatile long unsigned pvt_id`; only 15 IDs are available. `sst_wait_timeout()` writes `sst_state` without using `sst_set_fw_state_locked()`. Error paths must clear private IDs to avoid exhausting IPC slots. `sst_create_block_and_ipc_msg()` frees only the `ipc_post` shell on block allocation failure and must stay consistent with mailbox allocation behavior.

## Test/Build Signals
Runtime signals include no IPC timeout logs, no `PVT_ID error`, valid stream lookup for period callbacks, successful sync command responses, and balanced runtime PM autosuspend. Build signal is successful linkage of common IPC and stream helpers.
