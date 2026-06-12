# Research: sources/linux/sound/soc/sof/ipc.c

## Purpose
This file implements the generic SOF IPC layer that selects IPC version-specific operations and provides common transmit, reply, setup, and teardown helpers above platform transport code.

## Important APIs/data structures
Exported APIs include `sof_ipc_send_msg()`, `sof_ipc_tx_message()`, `sof_ipc_set_get_data()`, `sof_ipc_tx_message_no_pm()`, `snd_sof_ipc_get_reply()`, `snd_sof_ipc_reply()`, `snd_sof_ipc_init()`, and `snd_sof_ipc_free()`. Important data structures are `struct snd_sof_ipc`, `struct snd_sof_ipc_msg`, and `struct sof_ipc_ops`.

## Control flow
Initialization allocates `snd_sof_ipc`, initializes the TX mutex and waitqueue, selects `ipc3_ops` or `ipc4_ops` from `sdev->pdata->ipc_type`, validates mandatory operation groups, optionally calls version-specific init, and stores the ops pointer. Sending checks firmware state and disabled TX state, populates the shared IPC message under `ipc_lock`, calls the DSP transport send op, then version-specific TX code waits for completion. Reply handling reads version-specific reply data and wakes waiters. Freeing disables TX under the mutex and calls version-specific exit if present.

## Dependencies
The file depends on SOF private/audio structures, `ops.h`, Kconfig-selected `ipc3_ops` and `ipc4_ops`, mutexes, spinlocks, waitqueues, and platform DSP send-message ops.

## Integration points
This is the dispatch hub between SOF core users and IPC3/IPC4 implementations. PCM, topology, controls, firmware tracing, firmware loading, and PM all access version-specific behavior through `ipc->ops`.

## Risks
The single shared `ipc->msg` requires correct serialization with `tx_mutex`; callers that bypass it can corrupt message state. `sof_ipc_send_msg()` refuses traffic before `SOF_FW_BOOT_COMPLETE`, which is correct for normal IPC but must be considered for boot paths. Missing ops are fatal during init and can make a partially compiled IPC version unusable.

## Test/build signals
Build signals include IPC3/IPC4 Kconfig combinations compiling with mandatory ops. Runtime signals include successful IPC init, no "Missing IPC" errors, bounded payload checks returning `-ENOBUFS`, replies waking waiters, and clean IPC disable during device removal.
