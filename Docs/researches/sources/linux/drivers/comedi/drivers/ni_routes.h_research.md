# Research: sources/linux/drivers/comedi/drivers/ni_routes.h

## Purpose

`ni_routes.h` is the public contract for National Instruments signal-routing support inside the Comedi NI drivers. It defines the route-table data model, declares the lookup/validation APIs that convert logical signal names into hardware routing selections, and exposes helpers for enumerating valid routes and classifying channel namespaces such as PFI, RTSI trigger lines, and counters.

## Important APIs/data structures

- `struct ni_route_set` models one destination and the list of sources that may legally drive it.
- `struct ni_device_routes` groups all `ni_route_set` entries for one named board.
- `struct ni_route_tables` binds a device-specific valid-route graph to a family-specific register-value table.
- `ni_assign_device_routes()` selects the proper `ni_route_tables` entry for a board/family pair and is the handoff point from board discovery into routing support.
- `ni_find_route_set()`, `ni_route_set_has_source()`, `ni_route_to_register()`, and `ni_lookup_route_register()` are the core query APIs for searching route metadata and translating a route into a register encoding.
- `ni_count_valid_routes()` and `ni_get_valid_routes()` expose enumeration support for user-visible route listing.
- `ni_sort_device_routes()` prepares generated route tables for runtime use.
- Inline helpers `ni_rtsi_route_requires_mux()`, `route_is_valid()`, `channel_is_pfi()`, `channel_is_rtsi()`, and `channel_is_ctr()` provide cheap classification and validation wrappers.

## Control flow

This header encodes the intended lifecycle in its declarations and comments. A driver first calls `ni_assign_device_routes()` to populate a `struct ni_route_tables`. Runtime callers then use `ni_route_to_register()` or `route_is_valid()` to validate a specific source-to-destination path. Enumeration code uses `ni_count_valid_routes()` and `ni_get_valid_routes()` to walk all valid pairs. Generated device tables are expected to be normalized beforehand with `ni_sort_device_routes()`, implying an initialization phase before lookup-heavy runtime use.

`ni_route_to_register()` has a second-layer flow described in comments: it may return a direct register selector, a route that stops at an intermediate node such as `RGOUT0`, or a special value with `BIT(6)` set when the route must traverse RTSI board lines. `ni_rtsi_route_requires_mux()` is the fast path for distinguishing that special case.

## Dependencies

- Kernel types and errno definitions from `<linux/types.h>` and `<linux/errno.h>`.
- `<linux/bitops.h>` when `NI_ROUTE_VALUE_EXTERNAL_CONVERSION` is not already defined, because mux-required routes are encoded via `BIT(6)`.
- `<linux/comedi.h>` for the NI signal-name macros such as `NI_PFI()`, `TRIGGER_LINE()`, and counter-name ranges used by the inline classifiers.

## Integration points

- Generated per-device files populate `struct ni_device_routes` instances that satisfy this header’s contracts.
- The registry in `ni_routing/ni_device_routes.c` provides the board-name lookup pool consumed by `ni_assign_device_routes()`.
- Any driver code exposing route configuration or route enumeration to userspace must pass around `struct ni_route_tables` and consume the declared APIs rather than inspecting generated tables directly.
- Counter, PFI, and RTSI code can share the namespace helpers here instead of hard-coding numeric ranges.

## Risks

- `struct ni_route_set` and `struct ni_device_routes` contain mutable `int *` and `struct ni_route_set *` pointers rather than `const` members, even though the generated tables are static data. That makes accidental mutation technically possible.
- The comments show that some return values from `ni_route_to_register()` are not final hardware encodings but intermediate/mux markers. Callers that treat every non-negative value as a complete register program may misroute signals.
- `n_src` and `n_route_sets` are part of the public structures, but generated board files often rely on sentinel termination in their compound literals. Consumers must honor the intended preprocessing/sorting step instead of assuming those counters are preinitialized.
- Route classification helpers depend on numeric macro ranges from `comedi.h`; if those ranges ever change, the helpers stay correct only if the macros preserve contiguous numbering.

## Test/build signals

- The header is guarded by `_COMEDI_DRIVERS_NI_ROUTES_H`, so it is designed for widespread inclusion.
- Several comments document expected return codes such as `-ENODATA`, `-EINVAL`, and `-1`, which are the main observable API contract for unit or integration tests.
- The inline helpers are simple enough that compile-time breakage is a useful signal: if NI naming macros or struct layouts move, downstream generated route files and callers will fail quickly.
- The presence of dedicated enumeration and sorting APIs suggests runtime validation should include both direct route lookup and full route-list export paths.
