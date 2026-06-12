# Research: sources/linux/drivers/scsi/snic/snic_trc.h

## Purpose
This header defines the optional `snic` tracing facility and the `SNIC_TRC` macro used throughout the driver. With debugfs enabled, trace records are stored in a ring buffer; otherwise, trace calls degrade to conditional log messages.

## Important APIs/Data Structures
Under `CONFIG_SCSI_SNIC_DEBUG_FS`, `struct snic_trc_data` records timestamp, function name, host number, tag, and five data fields, while `struct snic_trc` manages the ring buffer, lock, read/write indexes, and enable flag. The header declares trace/debugfs lifecycle functions and trace-buffer accessors.

## Control Flow
When tracing is enabled, `SNIC_TRC()` calls `snic_trace()`, which obtains a record with `snic_get_trc_buf()`, writes data fields, and stores the timestamp last as a completeness marker. Without debugfs, `SNIC_TRC()` conditionally logs the same fields if SCSI logging is enabled.

## Dependencies
The debugfs path depends on `snic_glob->trc`, `jiffies`, spinlocks, and `simple_read_from_buffer`. The non-debugfs fallback depends on `snic_log_level` and `SNIC_DBG`.

## Integration Points
Trace calls appear in I/O queueing, completion, abort, reset, and cleanup paths. `snic_trc.c` implements the ring buffer; `snic_debugfs.c` exposes it through debugfs files.

## Risks
The trace record stores a raw function-name pointer rather than copying the string, which is fine for static `__func__` storage but not arbitrary dynamic names. `SNIC_TRC_ENTRY_SZ` is fixed at 64 bytes and relies on `struct snic_trc_data` packing matching that size. The header references `simple_read_from_buffer()` explicitly even though modern kernels export it through headers.

## Test/Build Signals
Two builds matter: with debugfs disabled to test the logging fallback, and with `CONFIG_SCSI_SNIC_DEBUG_FS` to compile trace buffer APIs and debugfs integration. Runtime signals are readable `trace` output and correct wraparound without partial records.
