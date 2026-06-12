# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_params_internal.h

## Purpose
This private header exposes the internal parameter-reset hook for AtomISP CSS parameter handling.

## Important APIs/Data Structures
The only API is `sh_css_param_clear_param_sets()`, which indicates an internal operation that clears cached or pending parameter sets. No data structures are defined here.

## Control Flow
There is no implementation in this header. The intended control flow is that internal CSS setup, teardown, or reset paths include this header and call `sh_css_param_clear_param_sets()` before rebuilding or discarding parameter state.

## Dependencies
The header has no includes beyond its guard. Its dependency is purely contractual: an implementation elsewhere must provide the symbol.

## Integration Points
It integrates with the broader `sh_css_params.*` implementation set, especially code that tracks dirty parameter blocks and host-to-firmware parameter sets.

## Risks
Because the header gives no arguments or return value, callers cannot distinguish partial cleanup failures. Misuse during an active pipeline could invalidate parameter state that SP/ISP code still expects.

## Test and Build Signals
Build signals are unresolved-symbol or prototype mismatch failures if the implementation diverges. Runtime signals are clean pipeline reset/reconfiguration behavior without stale ISP parameters after calling the clear hook.
