# Research: sources/linux/drivers/media/platform/amphion/vpu_cmds.c

## Purpose

This file implements firmware command submission for VPU instances and cores. It serializes commands, maps selected commands to expected responses, manages pending synchronous waits, sends RPC command packets through the mailbox trigger path, and provides high-level session helpers such as start, stop, abort, timestamp, and firmware reset.

## Important APIs/Data Structures

- `struct vpu_cmd_request` maps a command ID to the message ID and handled-stage expected before the command is considered complete.
- `struct vpu_cmd_t` owns one queued command packet, its command ID, response mapping, sequence key, and last-response counter target.
- `vpu_cmd_requests[]` declares synchronous command pairs for configure-codec, start, stop, abort, and reset-buffer.
- Public session APIs include `vpu_session_configure_codec()`, `vpu_session_start()`, `vpu_session_stop()`, `vpu_session_encode_frame()`, `vpu_session_alloc_fs()`, `vpu_session_release_fs()`, `vpu_session_abort()`, `vpu_session_rst_buf()`, `vpu_session_fill_timestamp()`, `vpu_session_update_parameters()`, and `vpu_session_debug()`.
- Core-level APIs are `vpu_core_snapshot()` and `vpu_core_sw_reset()`.

## Control Flow

- High-level helpers call `vpu_session_send_cmd()`, which allocates a command, queues it on `inst->cmd_q`, and optionally waits for the matching firmware response.
- `vpu_request_cmd()` runs under `core->cmd_lock`, assigns an incrementing `inst->cmd_seq`, appends the command, and calls `vpu_process_cmd_request()`.
- `vpu_process_cmd_request()` sends queued commands until it hits one requiring a response; that command becomes `inst->pending` and blocks later commands for the same instance.
- `vpu_session_process_cmd()` calls `vpu_iface_pre_send_cmd()`, sends the packed command through `vpu_cmd_send()`, runs post-send hooks, and records flow history.
- `vpu_cmd_send()` writes the command into the firmware RPC command buffer via `vpu_iface_send_cmd()`, issues a memory barrier, and triggers the `COMMAND` mailbox type.
- `vpu_response_cmd()` is called by message dispatch when a firmware message is seen and again after it is handled. If the message matches the pending command and handled-stage flag, `vpu_clear_pending()` wakes waiters and sends the next queued command.
- `sync_session_response()` waits on `core->ack_wq`; timeout marks the instance in `core->hang_mask`, clears pending command state, and returns an error.

## Dependencies

- `vpu_rpc.h` supplies command packing, send-buffer operations, pre/post-send hooks, and parameter update hooks.
- `vpu_mbox.h` supplies `vpu_mbox_send_type()` for firmware command interrupts.
- `vpu_defs.h` defines command/message IDs and mailbox message types.
- `vpu_dbg.c` provides `vpu_inst_record_flow()` through the shared header declarations.
- Kernel wait queues, lists, mutexes, atomics, and completions support queueing and synchronous waits.

## Integration Points

- Encoder and decoder front ends use these wrappers to start, stop, abort, reset buffers, send timestamps, allocate/release frame stores, and update parameters.
- `vpu_msgs.c` calls `vpu_response_cmd()` before and after instance message handling to satisfy commands that complete at receive time or after callback processing.
- Core suspend/debug paths use `vpu_core_snapshot()` and `vpu_core_sw_reset()` for firmware state capture and recovery.
- Firmware-specific command layouts are not encoded here; they are delegated to the active `vpu_iface_ops->pack_cmd` implementation.

## Risks

- Command serialization depends on `core->cmd_lock` and `inst->pending`; bypassing this path can interleave commands the firmware expects to be ordered.
- The handled-stage distinction matters. Some commands complete only after the message callback has configured memory or state, not when the raw message is first read.
- Timeout recovery clears pending commands and marks the core hang mask, which can unblock software while firmware is still in an unknown state.
- `vpu_core_keep_active()` sends NOOP as a firmware wakeup workaround; changes to wakeup timing can reintroduce rare start/configure hangs.
- `vpu_session_update_parameters()` updates interface-side parameters before sending the update command; a command failure may leave driver-side shared memory newer than firmware state.

## Test/Build Signals

- Build signal: all high-level command helpers are linked by encoder/decoder/core code.
- Runtime signal: debugfs flow history should show command/message pairs such as configure-codec/mem-request, start/start-done, stop/stop-done, and abort/abort-done.
- Failure signal: command timeout logs `sync session timeout`, sets `core->hang_mask`, and may trigger firmware debug or reset paths.
- Firmware signal: successful snapshot and software reset complete `core->cmp` through ISR processing.
