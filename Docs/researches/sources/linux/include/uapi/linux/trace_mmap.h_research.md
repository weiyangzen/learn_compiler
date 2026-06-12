# Research: sources/linux/include/uapi/linux/trace_mmap.h

## Purpose
This header defines the ABI for mmap-based access to tracing ring-buffer metadata.

## Important APIs/Data Structures
`struct trace_buffer_meta` describes the mapped meta page. It includes meta and structure sizes, sub-buffer sizing, reader state, flags, entry counters, overrun/read counters, and page-loss/touch counters. `TRACE_MMAP_IOCTL_GET_READER` asks the tracing file descriptor to switch or expose the reader sub-buffer.

## Control Flow
Userspace maps the tracing buffer metadata, reads `trace_buffer_meta` to discover ring geometry and counters, then uses the reader fields to consume sub-buffers. The ioctl advances or retrieves reader state as the producer writes events.

## Dependencies
It depends on `linux/types.h` for stable integer widths.

## Integration Points
It integrates tracing consumers with kernel ring-buffer mmap support and tracefs/perf-style event readers.

## Risks
The structure describes shared producer-consumer state. Readers must handle concurrent updates, respect `meta_struct_len`, and not assume future flag semantics.

## Test/Build Signals
Build checks should verify structure visibility and ioctl construction. Runtime signals include valid nonzero meta size, consistent sub-buffer counts, and monotonic counter behavior while trace events are produced.
