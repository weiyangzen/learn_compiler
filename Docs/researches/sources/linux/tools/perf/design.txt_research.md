# Research: sources/linux/tools/perf/design.txt

## Purpose

`design.txt` documents the original Linux performance counter/perf_event design. It explains the `sys_perf_event_open()` API, counter types, counting versus sampling modes, mmap ring buffers, control operations, and architecture requirements.

## Important APIs/Data Structures

- `sys_perf_event_open(struct perf_event_attr *..., pid_t pid, int cpu, int group_fd, unsigned long flags)` creates perf event file descriptors.
- `struct perf_event_attr` describes event configuration, sampling/counting mode, inheritance, privilege exclusions, mmap/comm records, and wakeup behavior.
- `enum perf_type_id` covers hardware, software, and tracepoint counters.
- `enum perf_hw_id` and `enum perf_sw_ids` list standardized hardware and software event ids.
- `enum perf_event_read_format` describes extra values returned by `read()`.
- `enum perf_event_record_format`, `struct perf_event_mmap_page`, `struct perf_event_header`, and `enum perf_event_type` describe sampling records and ring-buffer layout.
- Control operations include `ioctl(PERF_EVENT_IOC_ENABLE)`, `ioctl(PERF_EVENT_IOC_DISABLE)`, `ioctl(PERF_EVENT_IOC_REFRESH)`, and task-wide `prctl()` enable/disable calls.

## Control Flow

Users create one fd per virtual counter through `sys_perf_event_open()`, choosing task/cpu scope and optional group leader membership. Counting counters are read through `read()`, optionally with enabled/running time for multiplexing ratios. Sampling counters set an interrupt period and write event records to an mmap ring buffer; userspace observes readiness via poll/select/epoll or signals and reads records from the data pages. Counters can be enabled and disabled individually, by group, or for all groups on the current task.

## Dependencies

- Hardware PMUs provide hardware events when available.
- Software counters and hrtimers support architectures without hardware counters.
- Tracepoint events depend on ftrace event tracer IDs.
- Ring-buffer access depends on mmap and architecture-specific user counter read support.
- Architecture enablement requires at least `asm/perf_event.h` and atomic64 support, plus optional hardware PMU initialization.

## Integration Points

- The document is conceptual background for kernel perf_event and tools/perf code.
- It defines the ABI concepts used by helpers like `perf-sys.h`, event attribute setup in perf tools, and mmap sample processing.
- Architecture notes guide ports that select `HAVE_PERF_EVENTS` or `PERF_USE_VMALLOC`.

## Risks

- The document reflects an older perf design and uses older field names such as `irq_period` and `record_type`; modern kernel headers may have evolved.
- Treat it as historical/design context rather than the sole source for current ABI details.
- Architecture-specific notes in the document may be incomplete for newer architectures and PMUs.

## Test/Build Signals

- No build directly compiles this file.
- Its claims can be checked against current UAPI headers, `perf_event_open` behavior, and perf tool tests that create counting and sampling events.
- Documentation drift is indicated when examples or structure fields no longer match `include/uapi/linux/perf_event.h`.
