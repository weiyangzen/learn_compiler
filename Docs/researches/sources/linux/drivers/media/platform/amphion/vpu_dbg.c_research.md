# Research: sources/linux/drivers/media/platform/amphion/vpu_dbg.c

## Purpose

This file implements debugfs inspection and debug-trigger hooks for Amphion VPU devices, cores, and instances. It reports V4L2 queue state, VPU buffer state, format/crop metadata, stream-buffer usage, firmware RPC buffer pointers, firmware logs, and recent command/message flow history.

## Important APIs/Data Structures

- `struct print_buf_desc` describes the firmware log ring buffer layout stored in the core log memory.
- `vb2_stat_name[]` and `vpu_stat_name[]` map videobuf2 and Amphion buffer-state enums to readable strings.
- `vpu_dbg_instance()` prints per-instance state, queue/buffer status, formats, crop, stream-buffer usage, kfifo length, command/message flow, and codec-specific debug lines.
- `vpu_dbg_core()` prints core memory regions, power/state, firmware version, instance count, kfifo length, and RPC command/message ring pointers.
- `vpu_dbg_fwlog()` drains firmware log text from the firmware-owned ring.
- Public helpers create/remove debugfs files for instances and cores and record flow history: `vpu_inst_create_dbgfs_file()`, `vpu_inst_remove_dbgfs_file()`, `vpu_core_create_dbgfs_file()`, `vpu_core_remove_dbgfs_file()`, and `vpu_inst_record_flow()`.

## Control Flow

- Parent probe creates the root `amphion_vpu` debugfs directory; core probe calls `vpu_core_create_dbgfs_file()` for `core.<id>` and `fwlog.<id>` entries.
- Instance registration calls `vpu_inst_create_dbgfs_file()` to create `instance.<core>.<id>`; unregister removes it.
- Reading an instance file walks V4L2 source and destination queues, skips dequeued buffers, reports VB2/VPU state, optional frame-store id, stream-buffer occupancy, recent flow events, and codec-specific lines through `inst->ops->get_debug_info()`.
- Reading a core file accesses shared interface descriptors to report firmware command and message ring pointers.
- Writing an instance debugfs file sends a firmware debug command. Writing a core debugfs file resumes runtime PM and attempts firmware software reset when the core is powered with no active requests.
- Reading `fwlog.<id>` copies unread firmware log bytes and advances the firmware log read pointer.

## Dependencies

- Uses debugfs, seq_file, V4L2 mem2mem/videobuf2 APIs, runtime PM, and common VPU helpers.
- Calls command helpers `vpu_session_debug()` and `vpu_core_sw_reset()`.
- Calls `vpu_iface_get_power_state()` and reads `struct vpu_shared_addr` descriptors from the active interface.
- Relies on codec-specific `get_debug_info` callbacks from `vdec.c` and `venc.c`.

## Integration Points

- `vpu_drv.c` owns the root debugfs directory and removes it recursively on parent remove.
- `vpu_core.c` creates/removes core debugfs entries and instance entries through this file during probe/register/unregister.
- `vpu_cmds.c` and `vpu_msgs.c` record command/message flow through `vpu_inst_record_flow()`.
- Debug output reflects V4L2 buffer states managed by common V4L2 glue and codec front ends.

## Risks

- Debugfs readers inspect live queues and firmware-shared memory. Missing locks or stale instance/core pointers would risk races with streamoff or device removal.
- `vpu_dbg_fwlog()` advances the firmware log read pointer; reading debugfs is observational but can consume log data.
- Core debugfs write can reset firmware, so it is an operational control path, not just diagnostics.
- Formatting assumes buffer state enum values stay within the local name arrays; unknown states need safe fallback.

## Test/Build Signals

- Build signal: debugfs helpers link into core, command, and parent driver modules.
- Runtime signal: `/sys/kernel/debug/amphion_vpu/` should contain core, fwlog, and active instance files when the driver is loaded and sessions are open.
- Diagnostic signal: command/message flow history should show recent command IDs and firmware event IDs in chronological ring order.
- Firmware signal: fwlog reads should output firmware text when firmware logging is enabled and should not overflow seq buffers.
