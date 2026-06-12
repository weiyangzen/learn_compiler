# Research: sources/linux/drivers/net/ethernet/sfc/workarounds.h

## Purpose
This header centralizes hardware workaround predicates for SFC NIC revisions. It lets transmit and other driver code test known EF10 errata without duplicating revision and NIC-data checks.

## Important APIs/Data Structures
It defines `EFX_WORKAROUND_EF10(efx)`, `EFX_EF10_WORKAROUND_35388(efx)`, `EFX_WORKAROUND_35388(efx)`, and `EFX_EF10_WORKAROUND_61265(efx)`. These macros inspect `efx_nic_rev(efx)` and fields in `struct efx_ef10_nic_data`.

## Control Flow
There is no runtime control flow beyond macro expansion. Callers use these predicates to choose workaround paths for EF10-generation devices and specific bug flags.

## Dependencies
The header assumes callers have definitions for `efx_nic_rev()`, `EFX_REV_HUNT_A0`, and `struct efx_ef10_nic_data`. It does not include those definitions itself.

## Integration Points
TX and NIC register paths include this header when deciding whether to avoid or reroute operations affected by documented Solarflare Bugzilla issues, such as event-block register writes or moderation timer access.

## Risks
The macros cast `efx->nic_data` to EF10-specific data, so callers must only use EF10-specific predicates for devices with compatible NIC data. Revision checks around Hunt A0 are part of the correctness boundary.

## Test/Build Signals
Build signals are macro users compiling with the required NIC type definitions in scope. Runtime validation should cover NIC revisions and firmware-populated workaround flags to ensure affected devices enter workaround paths and unaffected devices do not.
