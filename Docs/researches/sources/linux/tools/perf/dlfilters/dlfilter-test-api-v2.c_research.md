# Research: sources/linux/tools/perf/dlfilters/dlfilter-test-api-v2.c

## Purpose

`dlfilter-test-api-v2.c` is a compatibility test dlfilter for the v2 perf dlfilter C API. It embeds the v2 ABI definitions and verifies newer loader behavior, especially the `machine_pid`, `vcpu`, `perf_dlfilter_al.priv`, and optional `al_cleanup()` additions.

## Important APIs/Data Structures

- Defines `PERF_DLFILTER_HAS_MACHINE_PID` to mark API support for `machine_pid` and `vcpu`.
- Local v2 copies of `struct perf_dlfilter_sample`, `struct perf_dlfilter_al`, and `struct perf_dlfilter_fns`.
- `struct perf_dlfilter_fns` includes `al_cleanup()` and a reduced reserved array compared with v0.
- `struct filter_data` tracks expected sample addresses and callback counts.
- Exported lifecycle/filter symbols match the dlfilter ABI: `start`, `filter_event_early`, `filter_event`, `stop`, and `filter_description`.

## Control Flow

The lifecycle mirrors the v0 test. `start()` verifies the dlarg contract and allocates state. `do_checks()` validates callback ordering, sample structure size, selected sample fields, event name prefix, perf event attributes, IP/address resolution, direct address resolution, and object code access. In the v2-specific address-resolution path, `check_address_al()` calls `perf_dlfilter_fns.al_cleanup()` when the callback is present. The early callback can filter immediately depending on the `do_early` mode; the normal callback filters after successful checks.

## Dependencies

- Depends on perf's dlfilter loader populating a v2-compatible function table.
- Uses Linux `perf_event.h` and `types.h`.
- The perf test harness must supply stable sample values and six dlarg arguments.

## Integration Points

- Validates forward compatibility between perf's current dlfilter loader and v2 compiled plugins.
- Checks optional cleanup semantics for address-location data returned by `resolve_address()`.
- Keeps ABI definitions independent of the current installed header to detect accidental incompatible changes.

## Risks

- Copied ABI structs can silently diverge from intended v2 definitions if not maintained.
- Hard-coded expected sample fields make the test brittle to harness changes.
- `al_cleanup()` is optional, so the test only proves cleanup works when the loader provides the function.

## Test/Build Signals

- Passing execution returns 0 from `start()` and `stop()` and non-negative filter decisions from the two callbacks.
- Verbose dlarg output names each callback and failing check.
- Build coverage catches missing JVMTI-independent Linux ABI types and dlfilter symbol expectations.
