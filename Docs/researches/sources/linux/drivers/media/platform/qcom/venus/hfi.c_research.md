# Research: sources/linux/drivers/media/platform/qcom/venus/hfi.c

## Purpose
`hfi.c` is the synchronous driver-facing wrapper around the Venus HFI implementation. It maps V4L2 codecs to HFI codecs, owns core/session state transitions, waits for firmware completions, and dispatches high-level session operations through `core->ops`.

## Important APIs/Data Structures
Important functions include `hfi_create()`, `hfi_destroy()`, `hfi_reinit()`, `hfi_core_init/deinit/suspend/resume()`, and all `hfi_session_*` lifecycle, buffer, property, and process functions. It uses `struct hfi_ops`, `struct hfi_core_ops`, `struct hfi_inst_ops`, completions, `core->instances`, `core->insts_count`, and `inst->state`.

## Control Flow
Core init calls the low-level `core_init`, waits up to one second for `core->done`, checks `core->error`, then marks `CORE_INIT`. Session init maps pixel format to HFI codec, calls low-level `session_init`, waits for completion, and advances `INST_INIT`. Start/stop/load/unload/deinit similarly validate state, issue a command, wait for the corresponding message, and update state.

## Dependencies
The file depends on completions, mutexes, lists, V4L2 pixel formats, `hfi_cmds` for version setup, and `hfi_venus` for the concrete queue/MMIO implementation.

## Integration Points
Frontends and helpers call this API rather than low-level HFI ops directly. `hfi_msgs.c` completes the waits and sets errors. `core.c` creates/destroys/reinitializes HFI around probe and SSR recovery.

## Risks
State-machine preconditions are strict and timeout-based. Lost firmware messages produce `-ETIMEDOUT`. Session IDs are pointer hashes, so command/message correlation depends on stable instance addresses. System-error paths short-circuit many operations with `-EIO`.

## Test/Build Signals
Build signals include low-level HFI symbol availability. Runtime signals include core init completion, correct session lifecycle transitions, no one-second timeouts, correct error propagation, and clean deinit with active or blocking sessions.
