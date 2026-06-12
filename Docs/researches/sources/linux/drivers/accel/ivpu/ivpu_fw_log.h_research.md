# Research: sources/linux/drivers/accel/ivpu/ivpu_fw_log.h

## Purpose
Defines the public firmware-log interface and log-level/buffer sizing constants used by the IVPU driver.

## Important APIs/Data Structures
- Log levels: `IVPU_FW_LOG_DEFAULT`, `DEBUG`, `INFO`, `WARN`, `ERROR`, and `FATAL`.
- Buffer sizing constants: `IVPU_FW_VERBOSE_BUFFER_SMALL_SIZE`, `IVPU_FW_VERBOSE_BUFFER_LARGE_SIZE`, and `IVPU_FW_CRITICAL_BUFFER_SIZE`.
- Global knob: `extern unsigned int ivpu_fw_log_level`.
- Public APIs: `ivpu_fw_log_print`, `ivpu_fw_log_mark_read`, and `ivpu_fw_log_reset`.

## Control Flow
The header is declarative, but it defines the logging lifecycle:
1. Firmware setup chooses buffer sizes using these constants.
2. Readers call `ivpu_fw_log_print` to dump buffers.
3. Consumers can mark logs as consumed with `ivpu_fw_log_mark_read`.
4. Reset paths can clear read cursors with `ivpu_fw_log_reset`.

## Dependencies
- Includes `<linux/types.h>` and `ivpu_drv.h`.
- Implemented by `ivpu_fw_log.c` and used by debugfs, coredump, and failure-handling code.

## Integration Points
- Firmware buffer allocation in `ivpu_fw.c` depends on the size constants.
- Debugfs and coredump paths use the printing and cursor-management APIs.

## Risks
- The log level influences verbose buffer size allocation, so changing defaults impacts memory footprint.
- The header does not encode any concurrency rules; callers must respect implementation assumptions about mapped buffers and device state.

## Test/Build Signals
- Build signal is link-time resolution of the public functions.
- Runtime signals are readable firmware logs, working cursor advancement, and correct buffer sizing for selected verbosity.
