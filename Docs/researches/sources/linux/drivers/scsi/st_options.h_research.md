# Research: sources/linux/drivers/scsi/st_options.h

## Purpose
This header defines compile-time default options for the Linux SCSI tape driver. It controls direct I/O attempts, buffering, asynchronous writes, read-ahead, door locking, filemark behavior, logical positioning, SYSV semantics, SILI use, default block size, scatter-gather sizing, and blocking-open wait time.

## Important APIs/data structures
The file is a macro-only configuration header. Important defaults include `TRY_DIRECT_IO`, `ST_NOWAIT`, `ST_IN_FILE_POS`, `ST_RECOVERED_WRITE_FATAL`, `ST_DEFAULT_BLOCK`, `ST_FIXED_BUFFER_BLOCKS`, `ST_MAX_SG`, `ST_FIRST_SG`, `ST_FIRST_ORDER`, `ST_TWO_FM`, `ST_BUFFER_WRITES`, `ST_ASYNC_WRITES`, `ST_READ_AHEAD`, `ST_AUTO_LOCK`, `ST_FAST_MTEOM`, `ST_SCSI2LOGICAL`, `ST_SYSV`, `ST_SILI`, and `ST_BLOCK_SECONDS`.

## Control flow
There is no executable control flow. `st.c` includes the header, initializes module parameters and per-drive/per-mode defaults from these macros, and later allows selected options to be changed through module parameters, boot options, ioctls, or sysfs-observed state.

## Dependencies
The header has no external dependencies beyond include guards. It is tightly coupled to `st.c`, which interprets these values when initializing global buffer size, direct-I/O policy, per-mode defaults, open behavior, and tape command semantics.

## Integration points
`st.c` uses these defaults in global variables such as `try_direct_io`, `st_fixed_buffer_size`, and `st_max_sg_segs`, and in per-tape fields such as `two_fm`, `fast_mteom`, `scsi2_logical`, `sili`, `immediate`, `do_auto_lock`, and mode flags for buffering, async writes, read-ahead, and SYSV semantics.

## Risks
Changing these macros alters driver-wide defaults and can change user-visible tape semantics. Enabling nowait behavior or async writes can surprise applications that assume command completion at syscall return. Buffer and scatter-gather defaults affect memory pressure and maximum transfer behavior. Direct I/O defaults interact with DMA alignment and user-page pinning.

## Test/build signals
Build signals include successful `st.c` compilation after macro changes. Runtime validation should cover open behavior, buffered and direct reads/writes, filemark behavior at close, read-ahead, asynchronous write completion, no-tape blocking waits, MTIOCTOP option overrides, and sysfs reporting of effective defaults.
