# Research: sources/linux/arch/alpha/lib/ev6-clear_page.S

## Purpose
Provides the EV6-optimized `clear_page` implementation, adding write-hint (`wh64`) prefetching to the generic page-zeroing loop.

## Important APIs/Data Structures
- Exported symbol: `clear_page`.
- Uses `wh64` and a 128-iteration 64-byte store loop.

## Control Flow
The routine seeds several future write-hint addresses, then loops over 64-byte chunks storing zeros while issuing `wh64` for upcoming cache lines. It conditionally advances the next hint address and exits after clearing the full page.

## Dependencies
- Linux export support.
- EV6-specific instruction availability, selected by the Alpha lib Makefile when `CONFIG_ALPHA_EV6` is enabled.

## Integration Points
- Replaces the generic `clear_page` symbol in EV6-targeted builds.

## Risks
- Performance depends on EV6 cache/memory behavior; using it on the wrong CPU target would be unsafe or ineffective.
- Hint-address scheduling is tuned and easy to degrade accidentally.

## Test/Build Signals
- Build selects this file only in EV6 configurations.
- Runtime signal is correct zeroed pages with better throughput on EV6-class CPUs.
