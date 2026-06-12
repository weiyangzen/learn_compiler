# Research: sources/linux/drivers/net/wireless/broadcom/b43/ppr.h

## Purpose

`ppr.h` defines the Power Per Rate data model and public helper APIs for b43 transmit power limits. It gives the rest of the driver a compact structure for CCK, OFDM, and HT/MCS power values and declares operations implemented in `ppr.c`.

The header intentionally stores all powers as bytes in qdbm/Q5.2 units.

## Important APIs/Data Structures

- Rate-count macros:
  - `B43_PPR_CCK_RATES_NUM` is 4.
  - `B43_PPR_OFDM_RATES_NUM` is 8.
  - `B43_PPR_MCS_RATES_NUM` is 8.
  - `B43_PPR_RATES_NUM` totals CCK, two OFDM groups, and four MCS groups.
- `struct b43_ppr_rates` names each logical rate group:
  - `cck`
  - `ofdm`
  - `ofdm_20_cdd`
  - `mcs_20`
  - `mcs_20_cdd`
  - `mcs_20_stbc`
  - `mcs_20_sdm`
- `struct b43_ppr` overlays the named rate groups with a flat `__all_rates` array for bulk iteration.
- Public APIs:
  - `b43_ppr_clear()`
  - `b43_ppr_add()`
  - `b43_ppr_apply_max()`
  - `b43_ppr_apply_min()`
  - `b43_ppr_get_max()`
  - `b43_ppr_load_max_from_sprom()`

## Control Flow

This header defines no executable flow. Its structure enables two access patterns:

1. Named rate-family access through `ppr->rates.*` when code needs semantic rate groups.
2. Flat array access through `ppr->__all_rates` when code needs to transform all power entries uniformly.

## Dependencies

- Includes `<linux/types.h>` for fixed-width integer and boolean types.
- Forward-declares `struct b43_wldev` and `enum b43_band` so users can include the header without pulling in the full b43 device definition.
- Implemented by `ppr.c`, which supplies the SPROM and transformation logic.

## Integration Points

- Embedded in N-PHY private state as the cached maximum TX power per rate.
- Used by TX power control code that needs board-derived or adjusted rate limits.
- Serves as the common contract between SPROM power data loading and PHY-specific TX power programming.

## Risks

- The union requires the named structure size to match `B43_PPR_RATES_NUM`; changing rate groups requires updating the count macro and preserving layout checks in the implementation.
- Values are `u8`, while operations may conceptually involve signed power deltas. Callers need to use helper functions for bounds handling instead of open-coding arithmetic.
- The header does not encode channel width beyond the current 20 MHz group names, so future width/rate additions would require a careful ABI-like structure change inside the driver.

## Test/Build Signals

- Build coverage comes from any file that includes `ppr.h`, especially `ppr.c` and N-PHY code using `struct b43_ppr`.
- The implementation's `BUILD_BUG_ON()` in `b43_ppr_clear()` is the main layout consistency signal.
- Unit-style validation can assert total rate count, group offsets through the union, and helper behavior for min/max/add transforms.
