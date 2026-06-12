# Research: sources/linux/include/linux/drbd_limits.h

## Purpose
This header defines DRBD administrative configuration ranges, defaults, and scale hints.

## Important APIs/data structures
- It declares min/max/default/scale macros for minor count, volumes, dialog refresh, ports, startup timeouts, network timeouts, ping intervals, buffer sizes, activity log extents, sync rates, congestion thresholds, resync planning, disk options, metadata layout, and related DRBD settings.
- `DEBUG_RANGE_CHECK` controls range-check debugging behavior.
- Naming follows `DRBD_<SETTING>_{MIN,MAX,DEF,SCALE}` to feed generated config schemas and validation code.

## Control flow
There are no functions. DRBD config parsers, netlink schema generation, and validation logic consume these macros to supply defaults and reject out-of-range values.

## Dependencies
The header is self-contained and uses preprocessor constants only.

## Integration points
`drbd_genl.h` uses many `*_DEF` macros as generic netlink field defaults. DRBD administrative tools and kernel validation must remain aligned with these limits.

## Risks
Changing limits or defaults is user-visible and may alter cluster behavior, compatibility, or validation semantics. Scale characters are part of the generated/user-facing configuration contract, so they must match the unit implied by each setting.

## Test/build signals
Build signals come from schema and validation code compiling with all referenced defaults. Runtime signals include accepted valid configuration values, rejected out-of-range requests, and expected defaults when `DRBD_GENL_F_SET_DEFAULTS` or absent optional fields are used.
