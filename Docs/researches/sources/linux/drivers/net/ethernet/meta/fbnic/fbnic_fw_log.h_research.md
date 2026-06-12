# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_fw_log.h

## Purpose
`fbnic_fw_log.h` declares the firmware log buffer format, entry format, readiness macro, formatting string, buffer size, and public firmware log APIs.

## Important APIs/Data Structures
- `FBNIC_FW_LOG_SIZE` sets a 512 KiB host-side firmware log buffer.
- `FBNIC_FW_LOG_FMT` standardizes debug output as index, Zephyr-like uptime timestamp, and message text.
- `struct fbnic_fw_log_entry` stores list linkage, log index, firmware timestamp in milliseconds, message length, and flexible message data.
- `struct fbnic_fw_log` stores backing buffer start/end, size, entry list, and a spinlock protecting list and entry access.
- `fbnic_fw_log_ready(_fbd)` checks whether the backing buffer is allocated.
- Public APIs include enable, disable, init, free, and write functions.

## Control Flow
There is no complex runtime flow in the header. Callers check readiness, initialize storage, request firmware logging, and later append or display entries through the implementation in `fbnic_fw_log.c`.

## Dependencies
- Linux spinlock, list, and integer type definitions.
- Forward declaration of `struct fbnic_dev`.
- The flexible array uses counted-by metadata for kernel bounds checking support.

## Integration Points
- Embedded as `fbd->fw_log` in the core fbnic device structure.
- Firmware parsing writes log entries, debugfs reads and formats them, and devlink health reporting mirrors local messages into the buffer.
- Firmware log enable/disable calls rely on mailbox transmit APIs declared in `fbnic_fw.h`.

## Risks
- The format string and timestamp interpretation must match the implementation and firmware timestamp units.
- The readiness macro only checks `data_start`; callers must still respect locking and lifecycle ordering.
- Flexible entry storage requires implementation to keep `len` and allocation boundaries consistent.

## Test/Build Signals
- Build validates that list/spinlock definitions are available to all includers.
- Runtime validation should show entries formatted through `FBNIC_FW_LOG_FMT` in debugfs and clean behavior when logging is disabled or freed.
