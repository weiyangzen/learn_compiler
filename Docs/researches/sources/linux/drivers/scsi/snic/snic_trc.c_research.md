# Research: sources/linux/drivers/scsi/snic/snic_trc.c

## Purpose
This optional file implements the `snic` trace ring buffer used when debugfs support is enabled. It allocates trace storage, returns writable records, formats records for debugfs reads, and tears the trace facility down.

## Important APIs/Data Structures
Important APIs are `snic_trc_init()`, `snic_trc_free()`, `snic_get_trc_buf()`, and `snic_get_trc_data()`. The implementation operates on `snic_glob->trc`, a `struct snic_trc` containing ring buffer pointer, lock, max index, read/write indexes, and enable flag.

## Control Flow
Initialization allocates `snic_trace_max_pages * PAGE_SIZE` with `vzalloc()`, initializes the spinlock, creates trace debugfs files, computes max entries from `SNIC_TRC_ENTRY_SZ`, resets indexes, and enables tracing. Writers call `snic_get_trc_buf()`, which reserves the current write slot, advances/wraps the write index, and advances the read index if the ring became full. Readers call `snic_get_trc_data()`, which returns `-1` if empty or if the timestamp marker is zero, advances the read index, and formats the record.

## Dependencies
The file depends on `snic.h`, `snic_trc.h`, vmalloc APIs, jiffies/time formatting, spinlocks, and debugfs setup/teardown functions implemented in `snic_debugfs.c`.

## Integration Points
The global init path in `snic_main.c` calls `snic_trc_init()` under debugfs config, and cleanup calls `snic_trc_free()`. Driver trace macros in `snic_trc.h` write into this buffer from queue, completion, and cleanup paths.

## Risks
The ring overwrites old records when full, which is intentional but means trace consumers can miss events under high load. `snic_get_trc_buf()` returns a pointer after dropping the lock, so the timestamp-last convention is the main protection against reading partial records. `snic_trc_free()` calls debugfs teardown even if initialization partially failed.

## Test/Build Signals
Build requires `CONFIG_SCSI_SNIC_DEBUG_FS`. Runtime signals include trace buffer allocation respecting `snic_trace_max_pages`, readable formatted trace records, wraparound without invalid indexes, and teardown without use-after-free while debugfs files are removed.
