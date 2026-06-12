# Research: sources/linux/tools/perf/util/print-events.h

## Purpose
`print-events.h` defines the callback interface used by perf event-listing code and declares the event, SDT, metric, and support-probing entry points.

## Important APIs/Data Structures
- `struct print_callbacks` contains lifecycle callbacks, event and metric printers, and a duplicate-PMU policy callback.
- `print_events()` prints all default event-list categories.
- `print_sdt_events()` and `metricgroup__print()` expose focused listing helpers.
- `is_event_supported()` probes event-open support for a type/config pair.

## Control Flow
Callers provide a `print_callbacks` instance and opaque `print_state`. Listing code calls callback methods instead of formatting directly, allowing text, JSON, or other frontends to share discovery logic.

## Dependencies
- Linux perf event and integer types.
- Forward declaration of `struct event_symbol`, though this header no longer uses it directly in the visible prototypes.

## Integration Points
- Shared by PMU registry printing, libpfm printing, and CLI event-list output implementations.
- Decouples event discovery from output presentation.

## Risks
- Callback argument order is long and easy to misuse; implementations must keep event alias, scale unit, deprecation, and descriptions aligned.
- `print_start` and `print_end` are defined in the interface but are not necessarily called by every helper.

## Test/Build Signals
- Build coverage comes from all event-listing backends.
- Tests should include at least one callback implementation that asserts received event fields and duplicate-PMU policy behavior.
