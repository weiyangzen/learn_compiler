# Research: sources/linux/sound/soc/intel/avs/debugfs.c

## Purpose
Implements AVS debugfs files for firmware registers, debug windows, probe points, firmware trace streaming, and trace control.

## Important APIs/data structures
Important APIs/data are `avs_logging_fw()`, `avs_dump_fw_log()/wakeup()`, file operations for `fw_regs`, `debug_window`, `probe_points`, `probe_points_disconnect`, `strace`, and `trace_control`, plus helpers `enable_logs()`, `disable_logs()`, `avs_debugfs_init()`, and `avs_debugfs_exit()`.

## Control flow
Debugfs init creates the AVS directory, initializes trace waitqueue/lock and timer defaults, then exposes read/write files. Register/debug-window reads snapshot SRAM to temporary buffers. Probe-point files translate integer arrays to IPC connect/disconnect operations. `strace` allocates a single-reader kfifo, blocks readers until firmware log data arrives, and releases remaining logs on close. `trace_control` enables or disables firmware logging resources and coordinates PM/D0ix state.

## Dependencies
Depends on debugfs, kfifo, waitqueues, AVS IPC probe/log APIs, SRAM address helpers, runtime PM, and chip-specific `enable_logs` DSP ops.

## Integration points
Initialized from `core.c` probe work after HDA setup and before firmware/board use; log notifications are processed through `ipc.c` into `avs_log_buffer_status_locked()` and the kfifo dump helpers.

## Risks
User input parsing is binary-integer-array based and strict about element counts. Logging holds runtime PM and disables D0ix until all resources are disabled; leaks or failed disables can affect power. `strace` allows only one open reader via kfifo initialization.

## Test/build signals
Build requires `CONFIG_DEBUG_FS`. Runtime signals are files under ASoC debugfs `avs`, successful probe-point IPCs, `trace_control` resource masks, and readable `strace` output.
