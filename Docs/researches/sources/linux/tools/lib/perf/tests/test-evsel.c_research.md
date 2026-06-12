# Research: sources/linux/tools/lib/perf/tests/test-evsel.c

## Purpose

`test-evsel.c` validates standalone libperf event selectors. It covers CPU and thread opens, enable/disable behavior, mmap-backed user-space counter reads, and read-format decoding for single and grouped events.

## Important APIs and Data Structures

The test uses `perf_evsel`, `perf_cpu_map`, `perf_thread_map`, `perf_event_attr`, `perf_counts_values`, `perf_event_mmap_page`, and internal evsel fields for manual group setup. Helper tests include `test_stat_cpu()`, `test_stat_thread()`, `test_stat_thread_enable()`, `test_stat_user_read()`, `test_stat_read_format_single()`, `test_stat_read_format_group()`, and `test_stat_read_format()`.

## Control Flow

CPU and thread tests open software counters and assert nonzero reads. The disabled test verifies a zero count before `perf_evsel__enable()` and a nonzero count afterward. User-read tests open hardware events, mmap the metadata page, check user counter capabilities on supported architectures, run increasing busy loops, and assert increasing deltas. Read-format tests iterate combinations of enabled/running time, ID, and lost counters for both single and grouped opens, skipping old kernels that reject a format.

## Dependencies

The file depends on Linux perf-event constants, libperf cpumap/threadmap/evsel APIs, internal evsel/test headers, and architecture/kernel support for direct user PMU reads.

## Integration Points

`main.c` calls `test_evsel()`. The test validates evsel behavior that evlist tests depend on, especially read decoding and enable/disable semantics.

## Risks

Hardware events and user-space PMU access can be unavailable due to permissions, architecture support, or kernel policy. Group tests manually set `leader` and `nr_members`, so internal layout changes can affect test validity.

## Test and Build Signals

Passing signals include nonzero software counts, disabled counts remaining zero before enable, readable mmap metadata, increasing hardware deltas, and correctly populated `val`, `ena`, `run`, `id`, and `lost` fields for all supported read formats.
