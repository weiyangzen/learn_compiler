# Research: sources/linux/include/uapi/linux/perf_event.h

## Purpose
This header defines the userspace ABI for `perf_event_open(2)`, perf event file descriptor ioctls, mmap metadata pages, sample formats, record formats, branch records, memory data source encoding, and perf ring-buffer records.

## Important APIs/Data Structures
Major enums define perf event types, hardware/software/cache event IDs, sample format bits, branch sample bits and classifications, register ABI, transaction flags, read formats, record types, ksymbol and BPF event types, callchain contexts, and perf flags. `struct perf_event_attr` is the central event configuration structure with versioned sizes through `PERF_ATTR_SIZE_VER9`. `struct perf_event_mmap_page` describes the metadata page and ring-buffer/AUX buffer pointers. `struct perf_event_header` prefixes records. Other structures include `perf_event_query_bpf`, `perf_ns_link_info`, `perf_branch_entry`, `union perf_mem_data_src`, and `union perf_sample_weight`.

## Control Flow
Userspace fills `struct perf_event_attr` and calls `perf_event_open`. It controls the returned fd with `PERF_EVENT_IOC_*` ioctls, reads counter values using the selected read format, or mmaps the fd to consume records from the perf ring buffer. If sampling is enabled, record payloads are parsed according to `perf_event_header.type`, `sample_type`, `read_format`, and `sample_id_all`.

## Dependencies
The header includes `<linux/types.h>`, `<linux/ioctl.h>`, and `<asm/byteorder.h>`. Endianness controls bitfield layouts for memory data source and sample weight structures.

## Integration Points
This ABI is used by `perf`, profilers, observability agents, BPF tracing tools, JIT/runtime symbol recorders, and hardware trace consumers. It integrates with PMUs, tracepoints, breakpoints, BPF, cgroups, namespaces, AUX tracing, and mmap ring buffers.

## Risks
`struct perf_event_attr.size` is critical for forward/backward compatibility. Record payloads are highly conditional on bitmasks and must be parsed in exact ABI order. Ring-buffer consumption requires memory barriers around `data_head` and `data_tail`; AUX buffers have similar rules. Bitfield layout depends on endian macros. Some raw sample payloads are explicitly not stable ABI.

## Test/Build Signals
Build tests should validate attr size constants and compile on both endian configurations. Runtime tests should open simple software and hardware events, exercise ioctls, read grouped and ungrouped formats, mmap and parse records, validate sample field ordering for selected `sample_type` combinations, and test BPF query and AUX behavior where supported.
