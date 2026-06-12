# Research: sources/linux/drivers/media/platform/amphion/vpu_cmds.h

## Purpose

This header declares the Amphion command API used by codec front ends, message dispatch, debugfs, and core recovery code. It hides command queueing and firmware response synchronization behind per-session and per-core helper functions.

## Important APIs/Data Structures

- Session lifecycle declarations: `vpu_session_configure_codec()`, `vpu_session_start()`, `vpu_session_stop()`, `vpu_session_abort()`, and `vpu_session_rst_buf()`.
- Per-frame/resource declarations: `vpu_session_encode_frame()`, `vpu_session_alloc_fs()`, `vpu_session_release_fs()`, and `vpu_session_fill_timestamp()`.
- Dynamic/configuration declarations: `vpu_session_update_parameters()` and `vpu_session_debug()`.
- Core recovery declarations: `vpu_core_snapshot()` and `vpu_core_sw_reset()`.
- Synchronization cleanup declarations: `vpu_response_cmd()` and `vpu_clear_request()`.

## Control Flow

- Codec files include this header and call session helpers when streamon, streamoff, drain, abort, frame submit, or firmware-resource response requires a command.
- Message handling includes this header to report firmware responses back into the command queue via `vpu_response_cmd()`.
- Instance teardown calls `vpu_clear_request()` to free pending and queued commands before removing the instance from a core.

## Dependencies

- Requires shared type declarations for `struct vpu_inst`, `struct vpu_core`, `struct vpu_fs_info`, and `struct vpu_ts_info` from `vpu.h`/`vpu_defs.h` include order.
- Implemented by `vpu_cmds.c`; callers depend on the command ID and message ID definitions in `vpu_defs.h` indirectly.

## Integration Points

- `vdec.c` uses the declared functions for decoder start/stop/abort, frame-store allocation/release, timestamp metadata, and debug command emission.
- `venc.c` uses them for configure/start/stop, runtime parameter update, and debug command emission.
- `vpu_core.c` uses core reset/snapshot helpers during restore, suspend, and debug-triggered reset.
- `vpu_msgs.c` uses response helpers to unblock synchronous command waiters.

## Risks

- The header exposes synchronous-looking helpers, but some commands complete only when message handling calls `vpu_response_cmd()` with the expected handled flag.
- Callers must hold the correct instance locks around state changes; the command API itself serializes firmware commands but not all V4L2 state.
- Teardown must call `vpu_clear_request()` before freeing instance state referenced by queued commands.

## Test/Build Signals

- Build signal: no caller should directly reach into `struct vpu_cmd_t`; all command use should compile through these declarations.
- Runtime signal: start/stop/configure helpers should return only after their expected firmware messages or a timeout.
- Error signal: failed helpers typically coincide with command timeout logs and core hang-state debug output.
