# Research: sources/linux/drivers/accel/ivpu/ivpu_fw_log.c

## Purpose
Implements parsing and printing of firmware tracing buffers stored in shared BOs, along with cursor management for incremental log reads.

## Important APIs/Data Structures
- Module parameter `ivpu_fw_log_level` selects default firmware verbosity.
- `fw_log_from_bo` validates a `struct vpu_tracing_buffer_header` inside a BO and advances an offset across potentially multiple log buffers.
- `fw_log_print_lines` sanitizes and prints line-oriented text.
- `fw_log_print_buffer` handles ring-buffer wrap logic and the `only_new_msgs` mode.
- Public APIs: `ivpu_fw_log_print`, `ivpu_fw_log_mark_read`, and `ivpu_fw_log_reset`.

## Control Flow
The implementation follows the tracing-buffer layout:
1. Iterate through one or more log headers inside a BO with `fw_log_from_bo`.
2. For each buffer, validate canary, header size, and total size bounds.
3. Print either all content or only unread content, handling wrap-around with `read_index`, `write_index`, and wrap counters.
4. Mark read cursors to the current write position or reset them to zero depending on the caller.

## Dependencies
- Includes Linux character helpers, memory mapping helpers, module parameter support, firmware ABI headers, and IVPU firmware/GEM types.
- Depends on mapped firmware log BOs created by `ivpu_fw.c`.

## Integration Points
- Used by debugfs log dumping, coredump generation, and non-coredump failure logging.
- Buffer-size selection is coordinated with `ivpu_fw.c` through the shared `ivpu_fw_log_level` parameter and constants in `ivpu_fw_log.h`.

## Risks
- The code trusts firmware-populated ring metadata after basic sanity checks; malformed headers can still degrade log visibility.
- Read/write index races are possible because firmware continues updating shared memory while the host reads it.

## Test/Build Signals
- Build signal is straightforward.
- Runtime signals are readable critical and verbose logs, correct incremental reads, and graceful handling of wrapped buffers or malformed headers.
