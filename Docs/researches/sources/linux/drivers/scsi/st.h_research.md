# Research: sources/linux/drivers/scsi/st.h

## Purpose
This header defines the private state structures, mode/partition constants, status values, and sense flag masks for the Linux SCSI tape driver. It is the durable data model used by `st.c` for command execution, buffering, per-mode behavior, partition state, statistics, and device lifetime.

## Important APIs/data structures
`struct st_cmdstatus` stores normalized sense data, residuals, sense flags, and fixed/deferred format state. `struct st_request` wraps one SCSI command, sense buffer, completion, bio, and owning tape. `struct st_buffer` tracks driver or direct-I/O buffering, reserved and mapped pages, request mapping data, buffer counters, and the last asynchronous request.

`struct st_modedef` stores per-mode defaults and the cdev/device pair for auto-rewind and non-rewind minors. `struct st_partstat` tracks per-partition read/write state, EOF/EOM state, setmark state, and known file/block position. `struct scsi_tape_stats` contains atomic counters and timing fields. `struct scsi_tape` is the central per-drive object with SCSI device pointer, lock, buffer, modes, partition status, drive capabilities, media status, position state, changed settings, lifetime reference, and stats.

## Control flow
The header has no executable code, but its constants drive `st.c` state machines. Minor-number macros define tape number and mode extraction. EOF values progress through filemark, EOM, and EOD states; `rw` values identify idle/reading/writing behavior; ready values distinguish ready, not-ready, and no-tape; door-lock values track explicit and automatic locks.

## Dependencies
The header includes completion, mutex, kref, and SCSI command definitions. It depends on kernel types used by the structures, including `struct scsi_device`, `struct scsi_sense_hdr`, `struct bio`, `struct rq_map_data`, `struct page`, `struct cdev`, and `struct device`.

## Integration points
`st.c` allocates and initializes `struct scsi_tape`, embeds it in the SCSI driver lifecycle, exposes `struct st_modedef` through sysfs device private data, maps `struct st_buffer` into block requests, and reports `struct scsi_tape_stats` through sysfs. User-visible MTIO state is derived from the per-partition and drive fields defined here.

## Risks
The structure fields are heavily interdependent: buffering, EOF state, block size, partition, and known position must be updated together after every read, write, space, seek, or error. Incorrect `ST_NBR_MODE_BITS` changes affect minor-number layout and maximum tape count. Direct-I/O fields require careful page pin/unpin discipline. Sense flag interpretation controls EOF/EOM behavior and can produce wrong user-visible status if mishandled.

## Test/build signals
Build signals include successful `st.c` compilation and correct minor-number macros for the configured mode count. Runtime validation should cover open/close for every mode and rewind variant, MTIOCGET/MTIOCPOS status, partition switching, EOF/EOM transitions, async write tracking, direct-I/O fallback, and sysfs statistics.
