# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/processpptables.h

## Purpose
`processpptables.h` declares the legacy PowerPlay table parser interface used by ASIC hardware managers.

## Important APIs/data structures
- `pptable_funcs` is the legacy `struct pp_table_func` implementation.
- `pp_tables_hw_clock_info_callback` defines the callback used to translate raw BIOS clock-level records into backend-specific hardware power-state fields.
- `pp_tables_get_num_of_entries()`, `pp_tables_get_entry()`, and `pp_tables_get_response_times()` expose common PPTable queries.

## Control flow
The header has no executable control flow. It establishes a typical use pattern: initialize through `pptable_funcs`, query state count, retrieve each entry with a clock-info callback, and query voltage/backbias response timing if needed.

## Dependencies
The header forward-declares `pp_hwmgr`, `pp_power_state`, and `pp_hw_power_state` to keep includes light. It relies on the compilation unit including definitions for `struct pp_table_func` and fixed-width integer types.

## Integration points
SMU10 and other PowerPlay hardware managers include this header to bind their backend callbacks to the generic AtomBIOS parser. The callback boundary is the main integration point between generic BIOS parsing and ASIC-specific state interpretation.

## Risks
The callback receives `const void *clock_info`, so the backend must know which AtomBIOS clock-info record format applies. The header does not encode table revision or clock record type, making parser/backend pairing important.

## Test/build signals
Compile-time validation should catch callback signature mismatches. Integration tests should verify that a hardware manager using `pptable_funcs` can initialize, enumerate states, and receive callback invocations for each DPM clock level.
