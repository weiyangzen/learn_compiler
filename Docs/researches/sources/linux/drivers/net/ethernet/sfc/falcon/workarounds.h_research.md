# Research: sources/linux/drivers/net/ethernet/sfc/falcon/workarounds.h

## Purpose
Centralizes Falcon hardware workaround predicates and bug-numbered feature gates used by RX, TX, PHY, and NIC code.

## Important APIs/data structures
- `EF4_WORKAROUND_FALCON_A(efx)` matches Falcon A revisions up to A1.
- `EF4_WORKAROUND_FALCON_AB(efx)` matches Falcon revisions up to B0.
- `EF4_WORKAROUND_10G(efx)` is currently unconditional.
- Bug-numbered macros map behavior to hardware issues, including TX parser padding, TSORT limits, RX event/reset problems, incomplete flushes, and overlength packet handling.

## Control flow
This header has no runtime control flow beyond macro expansion. Callers branch on the macros to enable hardware-specific paths such as minimum TX writes, conservative descriptor counts, RX reset recovery, and overlength packet handling.

## Dependencies
- Requires `ef4_nic_rev(efx)` and revision constants such as `EF4_REV_FALCON_A1` and `EF4_REV_FALCON_B0` from driver NIC headers included by callers.

## Integration points
- `rx.c` uses `EF4_WORKAROUND_8071()` when overlength RX events occur.
- `tx.c` uses `EF4_WORKAROUND_15592()` for minimum TX size and `EF4_WORKAROUND_5391()` for descriptor budgeting.
- Other Falcon files can include the same macro set for hardware-specific behavior.

## Risks
- Macro names encode historical bug IDs, so maintainers need external context or nearby comments to understand behavior.
- Revision predicates must remain aligned with actual hardware errata; widening or narrowing a predicate changes runtime behavior across all including files.
- `EF4_WORKAROUND_10G(efx)` ignores its argument and is always enabled, which can surprise readers expecting a real predicate.

## Test/build signals
- Build coverage comes from every caller compiling with the macros expanded.
- Runtime validation is indirect: affected hardware should avoid known errata symptoms such as RX reset, TX parser confusion, missing RX events, or stuck flushes.
