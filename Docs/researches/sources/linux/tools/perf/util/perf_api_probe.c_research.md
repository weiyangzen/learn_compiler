# Research: sources/linux/tools/perf/util/perf_api_probe.c

## Purpose
`perf_api_probe.c` probes whether the running kernel supports selected `perf_event_attr` fields and recording modes. It does this by opening a known event, toggling one attribute field, and reopening the event.

## Important APIs/data structures
Public APIs are `perf_can_sample_identifier`, `perf_can_comm_exec`, `perf_can_record_switch_events`, `perf_can_record_text_poke_events`, `perf_can_record_cpu_wide`, `perf_can_aux_sample`, `perf_can_record_build_id`, and `perf_can_record_cgroup`. Internal `setup_probe_fn_t` mutates one evsel's attr, `perf_do_probe_api` performs the two-open probe, and `perf_probe_api` chooses an online CPU and fallback event strings.

## Control flow
`perf_probe_api` selects the first online CPU and first tries `software/cpu-clock/u`. If that is inconclusive due to retryable errors, it scans a core PMU and tries cycles/instructions. `perf_do_probe_api` parses the event, opens it once, applies the setup mutation, and opens again. `EINVAL` on the second open means unsupported. CPU-wide probing directly opens a software CPU clock event with pid `-1`; AUX sample probing relies on the kernel returning `E2BIG` when the attr size is too small for `aux_sample_size`.

## Dependencies
It depends on perf syscall wrappers, cloexec flag support, evlist/evsel, parse-events, PMU scanning, CPU maps, errno, and close.

## Integration points
Record/stat feature negotiation code can call these functions before enabling optional sample fields or record types. The probes depend on parse-events to create a valid base event.

## Risks
Probes can return false because of permissions, unavailable PMUs, or CPU-map failures rather than true kernel lack of support. A static `pid` falls back from `-1` to `0` after `EACCES`, affecting later probes. AUX sample detection intentionally interprets kernel attr-size validation behavior.

## Test/build signals
Tests should run on kernels with and without each attribute field, under restricted `perf_event_paranoid` settings, and on systems where software events are blocked but hardware core events are available.
