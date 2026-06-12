# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_hpd.h

## Purpose
Declares basic HPD helpers for link state, filtering, GPIO lookup, HPD line mapping, and DPIA HPD querying.

## Important APIs/Data Structures
- `get_hpd_line()` maps a link to an HPD source ID.
- `program_hpd_filter()` programs default HPD debounce/filter values.
- `dpia_query_hpd_status()` is declared for USB4 DP tunnel HPD state.
- `link_get_hpd_state()`, `link_enable_hpd()`, `link_disable_hpd()`, and `link_enable_hpd_filter()` expose link-level HPD operations.
- `link_get_hpd_gpio()` returns a GPIO IRQ object for a BIOS link ID.

## Control Flow
The header has no executable logic. It defines the HPD utility API for detection and link-management code.

## Dependencies
- Includes `link_service.h` for `struct dc_link`, BIOS, GPIO service, and HPD source types.

## Integration Points
- Bridges link detection, encoder HPD callbacks, GPIO IRQ lookup, and DPIA-specific HPD handling.
- Consumers can use the same header for native connector HPD and USB4 tunnel HPD status.

## Risks
- The header declares `dpia_query_hpd_status()` but the implementation is not in this listed file, so consumers depend on another translation unit at link time.
- Callers must manage GPIO object lifetimes when using `link_get_hpd_gpio()` directly.

## Test/Build Signals
- Compile-time checks validate HPD helper signatures.
- Runtime coverage comes from connector detection, HPD IRQ routing, and filter programming behavior.
