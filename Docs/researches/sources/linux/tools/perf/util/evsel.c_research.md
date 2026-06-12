# Research: sources/linux/tools/perf/util/evsel.c

## Purpose
`evsel.c` is the main implementation for perf event selectors. It builds and clones `struct evsel` objects, derives sample layouts from `perf_event_attr`, applies recording options and per-event config terms, opens and closes `perf_event_open` file descriptors, parses kernel event records into `struct perf_sample`, manages event groups and IDs, and formats fallback/error behavior when an event cannot be opened.

## Important APIs and Data Structures
- `struct evsel` is defined in `evsel.h`; this file initializes, mutates, and frees its libperf `core`, names, PMU pointer, counts, config terms, BPF/filter state, group metadata, and sample parsing flags.
- `struct perf_missing_features perf_missing_features` records kernel feature probes such as `sample_id_all`, `clockid`, `write_backward`, `branch_hw_idx`, `aux_output`, `read_lost`, and `defer_callchain`.
- Lifecycle APIs include `evsel__object_config`, `evsel__init`, `evsel__new_idx`, `evsel__clone`, `evsel__exit`, and `evsel__delete`.
- Configuration APIs include `evsel__config`, `evsel__config_callchain`, `evsel__set_sample_id`, `__evsel__set_sample_bit`, `__evsel__reset_sample_bit`, `evsel__set_filter`, `evsel__append_tp_filter`, `evsel__append_addr_filter`, `evsel__set_config_if_unset`, and `evsel__get_config_val`.
- Runtime/open APIs include `evsel__prepare_open`, `evsel__open`, `evsel__open_per_cpu`, `evsel__open_per_thread`, `evsel__open_per_cpu_and_thread`, `evsel__close`, `evsel__enable`, and `evsel__disable`.
- Parsing APIs include `evsel__parse_sample`, `evsel__parse_sample_timestamp`, `evsel__id_hdr_size`, `format_field__intval`, `evsel__rawptr`, `evsel__intval`, and `evsel__taskstate`.
- Group/stat helpers include `evsel__leader`, `evsel__set_leader`, `evsel__remove_from_group`, `evsel__store_ids`, `evsel__source_count`, `evsel__set_needs_uniquify`, and `evsel__uniquify_counter`.

## Control Flow
Creation starts with `evsel__new_idx`, which allocates the configured object size, calls `evsel__init`, then applies special defaults for BPF output and clock events. Parsed event terms are copied with `copy_config_terms` and later consumed by `evsel__apply_config_terms` inside `evsel__config`. `evsel__config` sets baseline sample bits, inheritance, read format, mmap/comm/task tracking, branch/callchain settings, and target-specific enable/disable semantics.

Opening flows through `evsel__open` or the per-CPU/per-thread wrappers into `evsel__open_cpu`. It prepares fd arrays, installs open flags, disables known-missing features, handles tool/hwmon/DRM PMUs separately, then loops over CPUs and threads calling `sys_perf_event_open`. Failures can remove missing threads, raise `RLIMIT_NOFILE`, probe missing kernel features, retry with precise-IP fallback, or close already-opened descriptors.

Sample parsing starts from `evsel__parse_sample`. It initializes `struct perf_sample`, handles deferred callchain and non-sample records, checks fixed sample size, then walks the record payload in `sample_type` order. Each optional block performs bounds checks before assigning IDs, IP, TID, time, read values, callchains, raw data, branch stacks, registers, stacks, weights, data source, transaction, cgroup, page-size, and AUX data. Cross-endian inputs are handled with targeted swaps, including bitfield-specific branch flag swapping.

## Dependencies
This file depends heavily on libperf internals (`perf_evsel__*`, CPU/thread maps, fd/id arrays), Linux `perf_event_attr` ABI definitions, PMU helpers, event parsing, BPF counter/filter helpers, callchain and branch parsing, cgroup state, procfs/sysfs helpers, xyarray counts, and optional libtraceevent tracepoint format access. It also calls architecture weak hooks for hardware names, sample weight selection, post-configuration, ratio-to-previous handling, and strerror extension.

## Integration Points
`evlist` owns and iterates evsels; `parse-events` and metric code populate names, PMUs, groups, filters, and config terms before this file configures/open them. Record/stat/report/script paths rely on the sample parser and field extraction helpers. BPF counter, tool PMU, hwmon, DRM, auxtrace, and TPEBS support plug into the open/config/close path. Error strings and fallback behavior feed user-facing perf command diagnostics.

## Risks
Sample parsing is ABI-sensitive: the parser must stay in exact kernel `PERF_SAMPLE_*` layout order, and overflow checks must cover every variable-length block. Missing-feature probing mutates global state and can affect later events. Group fd lookup and partial-open cleanup are fragile because failures occur inside nested CPU/thread loops. Config term handling must preserve explicit user changes while allowing defaults. Cross-endian branch bitfield handling is easy to regress because a normal byte swap is insufficient.

## Test and Build Signals
Build coverage should include perf with and without optional libtraceevent, BPF skeleton, libdw, and architecture hooks. Functional signals include perf event open tests, record/report sample parsing tests, tracepoint field extraction, branch stack and callchain recording, event fallback diagnostics under restricted `perf_event_paranoid`, and cross-endian perf.data parsing. Existing debug output around `sys_perf_event_open` and test-attr support is intended for perf test scripts.
