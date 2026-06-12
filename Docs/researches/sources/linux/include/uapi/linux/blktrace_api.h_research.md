# Research: sources/linux/include/uapi/linux/blktrace_api.h

## Purpose
`blktrace_api.h` defines the public trace record ABI for block I/O tracing. It exposes trace category bits, action encodings, notify events, trace record structures, remap records, setup-state values, and user setup structures for original and extended blktrace formats.

## Important APIs/data structures
- Trace categories:
  - `enum blktrace_cat` defines read/write, flush, sync, queue, requeue, issue, complete, filesystem, passthrough, notify, readahead, metadata, discard, driver-data, FUA, zoned operations, and write-zeroes categories.
  - `BLK_TC_END_V1` and `BLK_TC_END_V2` mark the highest category bit for trace format generations.
  - `BLK_TC_SHIFT` and `BLK_TC_ACT(act)` embed category masks into action words.
- Actions and notifications:
  - `enum blktrace_act` defines base action numbers for queue, merge, request allocation, requeue, issue, complete, plug/unplug, insert, split, remap, abort, driver data, zone plug/unplug, and cgroup tagging.
  - `enum blktrace_notify` defines process, timestamp, message, and cgroup notify events.
  - `BLK_TA_*` and `BLK_TN_*` macros combine base action IDs with category bits.
- Trace record formats:
  - `BLK_IO_TRACE_MAGIC`, `BLK_IO_TRACE_VERSION`, and `BLK_IO_TRACE2_VERSION` identify records.
  - `struct blk_io_trace` is the v1 record with 32-bit `action`.
  - `struct blk_io_trace2` is the v2 record with 64-bit `action`, larger padding, and support for higher category bits.
  - `struct blk_io_trace_remap` stores remap device and sector data in big-endian fields.
- Setup structures:
  - `struct blk_user_trace_setup` uses a 32-byte name and 16-bit `act_mask`.
  - `struct blk_user_trace_setup2` uses a 64-byte name, 64-bit `act_mask`, flags, and reserved extension space.

## Control flow
The header defines the event encoding consumed by tracing tools:
- User space configures tracing with a setup structure, selecting action/category masks and buffer sizing.
- The kernel emits `blk_io_trace` or `blk_io_trace2` records containing sequence, timestamp, sector, byte count, action, pid, device, cpu, error, and trailing PDU length.
- Consumers decode action values by separating the low action ID from category bits shifted by `BLK_TC_SHIFT`.
- Remap events include a trailing `blk_io_trace_remap` payload.
- Notify records carry process, timestamp, or message metadata rather than normal I/O event details.

## Dependencies
- Includes `linux/types.h` for fixed-width UAPI types and endian-annotated fields.
- Uses `u64` in `BLK_TC_ACT`, so consumers need the UAPI type definitions from the include.
- The ioctl command definitions that use these setup structures are outside this header.

## Integration points
- Integrates with kernel block tracepoints and user-space tools that parse blktrace streams.
- V2 structures integrate newer category bits beyond the original 16-bit action mask, including zoned operations and write-zeroes.
- Remap records integrate with device-mapper or partition remapping visibility.
- Cgroup action/notify values share bit identity through `__BLK_TA_CGROUP` and `__BLK_TN_CGROUP`.

## Risks
- V1 `act_mask` and `action` fields cannot represent all V2 categories; consumers must select the correct setup and record format.
- Trace records can have trailing PDU data of length `pdu_len`; parsers must bounds-check before reading optional payloads.
- Action values combine ID and category bits, so direct equality tests against base `__BLK_TA_*` values can be wrong.
- `blk_io_trace_remap` fields are big-endian, unlike most trace record scalar fields.
- Name buffers are fixed-size outputs and may not be NUL-terminated if filled completely.

## Test/build signals
- Compile tests should verify both setup structures and both trace record structures on 32-bit and 64-bit builds.
- Parser tests should cover v1 and v2 magic/version values, large category bits, remap PDUs, notify events, and cgroup-tagged events.
- ABI tests should check structure sizes and offsets, especially the 64-bit `action` position in `blk_io_trace2`.
- Trace smoke tests should compare generated event streams against the selected action mask and ensure unsupported v1 categories are not silently misdecoded.
