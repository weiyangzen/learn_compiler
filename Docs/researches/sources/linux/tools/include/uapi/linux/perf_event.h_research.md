# Research: sources/linux/tools/include/uapi/linux/perf_event.h

## Purpose
This header is the userspace ABI for `perf_event_open(2)`: it defines event types, configuration bits, sample record formats, mmap metadata, ioctls, read formats, and memory data-source encodings used by perf tooling and trace consumers.

## Important APIs/Data Structures
The central structure is `struct perf_event_attr`, whose versioned `size` field and many bitfields configure event source, sampling, inheritance, mmap records, branch sampling, aux buffers, cgroup data, and clock behavior. Record parsing depends on `enum perf_event_type`, `struct perf_event_header`, `struct perf_event_mmap_page`, branch stack structures, `union perf_mem_data_src`, and `union perf_sample_weight`. Important constants include `PERF_TYPE_*`, `PERF_COUNT_*`, `PERF_SAMPLE_*`, `PERF_FORMAT_*`, `PERF_RECORD_*`, `PERF_EVENT_IOC_*`, and `PERF_FLAG_*`.

## Control Flow
The file has no runtime implementation. The intended flow is: populate `perf_event_attr`, call `perf_event_open`, optionally mmap the event fd, control it with ioctls, then parse read or ring-buffer records according to selected `sample_type` and `read_format` bits.

## Dependencies
It includes `<linux/types.h>`, `<linux/ioctl.h>`, and `<asm/byteorder.h>`. Consumers also need the syscall number for the target architecture and must match kernel record layouts exactly.

## Integration Points
It is consumed by `perf`, BPF perf event arrays, tracing utilities, profilers, and local tools such as `tools/kvm/kvm_stat/kvm_stat`, which mirrors a small `perf_event_attr` subset through Python `ctypes`.

## Risks
This is a dense ABI surface with many append-only layouts. Risks include mis-sized `perf_event_attr`, invalid combinations of sampling bits, endian mistakes in branch/memory records, and parser drift when new record fields are added. Permission checks such as `perf_event_paranoid` and capabilities also affect runtime behavior.

## Test/Build Signals
Header build coverage catches syntax and type dependencies. Runtime signals include successful `perf_event_open`, ioctl enable/reset/disable behavior, mmap page version handling, and record parsing tests that exercise selected sample formats.
