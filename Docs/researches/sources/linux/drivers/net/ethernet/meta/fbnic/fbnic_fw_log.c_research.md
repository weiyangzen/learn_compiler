# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_fw_log.c

## Purpose
`fbnic_fw_log.c` implements an in-memory circular firmware log buffer and the enable/disable commands that ask firmware to send logs to the host. It stores firmware log entries for debugfs and health-report visibility.

## Important APIs/Data Structures
- `fbnic_fw_log_init()` allocates a `FBNIC_FW_LOG_SIZE` vmalloc buffer, initializes the entry list, size bounds, and spinlock.
- `fbnic_fw_log_free()` clears the list, frees the buffer, and marks the log unavailable.
- `fbnic_fw_log_enable()` sends a firmware log enable request and conditionally asks for historical logs based on firmware version.
- `fbnic_fw_log_disable()` sends a firmware log disable request.
- `fbnic_fw_log_write()` appends an indexed, timestamped string entry to the circular buffer using `struct fbnic_fw_log_entry`.

## Control Flow
Initialization must happen before firmware log writes. Enabling first checks readiness, disables historical requests for firmware older than `MIN_FW_VER_CODE_HIST`, and sends a firmware TLV request. When a firmware log TLV or devlink health report calls `fbnic_fw_log_write()`, the function picks the next aligned buffer location, wraps to the start if necessary, removes list entries overlapped by the new entry, writes metadata and message text, and inserts the entry at the list head. Freeing removes list state and deallocates the backing buffer.

## Dependencies
- Linux spinlocks and vmalloc APIs.
- `fbnic.h` for `struct fbnic_dev` and device logging.
- `fbnic_fw.h` for `fbnic_fw_xmit_send_logs()` and firmware version gates.
- `fbnic_fw_log.h` for entry/log structures, size constants, and readiness macro.

## Integration Points
- `fbnic_fw.c` parses firmware log TLVs and writes entries here.
- `fbnic_debugfs.c` reads `fbd->fw_log.entries` in reverse order and formats timestamps.
- `fbnic_devlink.c` writes health report messages to the same log when available.
- Firmware mailbox teardown calls should disable log transmission before the mailbox stops processing interrupts.

## Risks
- Log entries live inside a raw vmalloc buffer and are also linked in a list; overlap removal must be correct to avoid list corruption.
- `entry->len` is set from `strlen(msg) + 1`, and `entry_end` adds another byte through `entry->msg + msg_len + 1`; this conservative sizing should be kept consistent with `strscpy()`.
- Writes from firmware before initialization return `-ENOSPC` and log an error.
- Holding a spinlock during list mutation is necessary, but readers must use the same lock.

## Test/Build Signals
- Build signals require `struct fbnic_fw_log` and firmware transmit declarations to match.
- Runtime signals include successful log enable request, firmware log entries visible in debugfs `fw_log`, clean disable without warnings, and no list corruption after wraparound.
- Version-specific testing should verify historical log requests are suppressed or enabled according to firmware thresholds.
