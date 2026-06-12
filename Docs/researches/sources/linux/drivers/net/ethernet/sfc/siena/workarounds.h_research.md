# Research: sources/linux/drivers/net/ethernet/sfc/siena/workarounds.h

## Purpose
`workarounds.h` centralizes hardware workaround predicates and bug-number macros used by the Siena driver family.

## Important APIs/data structures
- `EFX_WORKAROUND_SIENA(efx)` matches Siena A0.
- `EFX_WORKAROUND_EF10(efx)` matches Hunt A0 and newer EF10 revisions.
- `EFX_WORKAROUND_10G(efx)` is always true for this driver family.
- Bug macros include `EFX_WORKAROUND_7884`, `EFX_WORKAROUND_17213`, and `EFX_EF10_WORKAROUND_61265(efx)`.

## Control flow
The header contains only preprocessor predicates. Callers use these macros to gate hardware-specific behavior.

## Dependencies
It depends on `efx_nic_rev()`, revision constants such as `EFX_REV_SIENA_A0` and `EFX_REV_HUNT_A0`, and for EF10 workaround 61265 it assumes `efx->nic_data` can be cast to `struct efx_ef10_nic_data`.

## Integration points
Siena source files include this header for interrupt, I2C, timer, or revision-specific workaround decisions. Although present under the Siena directory, one macro explicitly targets EF10-style NIC data.

## Risks
Macros evaluate their `efx` argument and assume valid NIC data types for the matching hardware. Misusing the EF10 macro on Siena private data would be invalid. Workaround names are numeric bug references, so call sites need comments or surrounding context for maintainability.

## Test/build signals
Build signals are availability of revision constants and EF10 private data definitions where used. Runtime signals are indirect: workaround-gated behavior should avoid known hardware failure modes such as legacy interrupt storms or moderation-timer access issues.
