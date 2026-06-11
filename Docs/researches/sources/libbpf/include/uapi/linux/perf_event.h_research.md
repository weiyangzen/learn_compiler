# Research: sources/libbpf/include/uapi/linux/perf_event.h

Source group: `group-004752-8a1abef71386`
Grouped report: `Docs/researches/groups/group-004752-8a1abef71386_research.md`

## `sources/libbpf/include/uapi/linux/perf_event.h`
Purpose: major UAPI definition for `perf_event_open`, perf record formats, mmap page ABI, ioctl numbers, event/sample enums, and memory/branch metadata encodings. This is central for libbpf features that attach BPF to perf events or consume perf buffers.

Important symbols/configuration: event type enums (`perf_type_id`, `perf_hw_id`, `perf_sw_ids`), sample format bits `PERF_SAMPLE_*`, branch sample bits, `struct perf_event_attr` with versioned size constants `PERF_ATTR_SIZE_VER0..VER9`, ioctl numbers `PERF_EVENT_IOC_*`, `struct perf_event_mmap_page`, record misc flags, `struct perf_event_header`, `enum perf_event_type`, `union perf_mem_data_src`, `struct perf_branch_entry`, and `union perf_sample_weight`.

Dependencies/integration: includes `<linux/types.h>`, `<linux/ioctl.h>`, and `<asm/byteorder.h>`. This header exposes both syscall input ABI and ring-buffer output ABI.

Risks/study notes: this file is dense with versioning, bitfields, endian-sensitive unions, and overloaded record formats controlled by `sample_type`/`read_format`; parsing errors are easy. Comments are effectively part of the ABI contract because many payload layouts are conditional.
