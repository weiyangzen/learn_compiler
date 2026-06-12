# Research: sources/linux/tools/perf/util/pfm.c

## Purpose
`pfm.c` adds optional libpfm4 integration so perf can parse libpfm event names and list libpfm-provided PMU events.

## Important APIs/Data Structures
- `parse_libpfm_events_option()` parses a command-line event string into `evsel` entries using `pfm_get_perf_event_encoding()`.
- `print_libpfm_events()` iterates present libpfm PMUs and prints supported events through `struct print_callbacks`.
- `is_libpfm_event_supported()` probes whether an encoded libpfm event can be opened on the current system.
- `pfm_event_info_t`, `pfm_pmu_info_t`, and `pfm_event_attr_info_t` carry libpfm metadata.

## Control Flow
The parser initializes libpfm, splits the input on commas and group braces, encodes each event into a `perf_event_attr`, creates an `evsel`, marks it as a libpfm event, and attaches group leadership when braces are used. The printer initializes libpfm, walks present non-`PFM_PMU_PERF_EVENT` PMUs, gathers event and attribute metadata, verifies support by opening the event, and emits base events plus supported umasks.

## Dependencies
- External libpfm4 header and library through `<perfmon/pfmlib_perf_event.h>`.
- Perf `evlist`, `evsel`, `parse-events`, CPU/thread maps, PMU lookup, and print callback APIs.
- Kernel-style error constants and string buffer helpers.

## Integration Points
- Used by command-line event parsing when libpfm support is compiled in.
- Feeds `perf list` output through the same callback interface as PMU and metric printing.
- Maps libpfm-encoded attr types back to perf PMUs with `perf_pmus__find_by_type()`.

## Risks
- Parsing of groups is simple and rejects nested groups; malformed brace sequences can fail the whole option.
- Support checks open events on the host and are sensitive to permissions, `perf_event_paranoid`, PMU availability, and `exclude_kernel` behavior.
- Event name buffers are fixed-size, so unusually long libpfm PMU or event names may be truncated in printed names.

## Test/Build Signals
- Build is conditional on `HAVE_LIBPFM`; without it, the header supplies no-op stubs.
- Runtime signals include successful parsing of `PMU::EVENT` strings and `perf list` showing `PFM event` entries on systems with libpfm data.
- Tests should include grouped libpfm events, unsupported events, permission fallback with `exclude_kernel`, and umask listing.
