# Research: sources/linux/drivers/gpu/drm/tegra/mipi-phy.c

## Purpose
`mipi-phy.c` provides default MIPI D-PHY timing calculation and validation helpers for Tegra display interfaces such as DSI.

## Important APIs/data structures
The exported functions are `mipi_dphy_timing_get_default()` and `mipi_dphy_timing_validate()`. Both operate on `struct mipi_dphy_timing`, whose fields represent D-PHY global timing parameters in nanoseconds.

## Control flow
`mipi_dphy_timing_get_default()` fills a timing structure using formulas and bounds derived from the MIPI D-PHY v1.2 specification. It uses the supplied unit interval `period` to compute timing fields that scale with bit period, including high-speed prepare/zero/settle/trail. `mipi_dphy_timing_validate()` checks each field against the specification-derived minimums, maximums, or exact relationships and returns `-EINVAL` on the first invalid field.

## Dependencies
The file depends on Linux errno/kernel helpers and the local `mipi-phy.h` structure definition. It does not touch hardware directly.

## Integration points
DSI/PHY configuration code can request defaults and validate board- or mode-specific timings before programming hardware. The helper centralizes timing math so display drivers avoid duplicating spec formulas.

## Risks
The defaults assume reverse-direction HS support for `hstrail` because there is only one setting and no direction parameter. All units are nanoseconds, so callers must pass `period` in compatible units. Validation returns only a generic error, making it hard to identify the failed field without additional caller logging.

## Test/build signals
Unit-style tests can verify defaults pass validation across expected bit periods and that each boundary check rejects out-of-range values. Build coverage comes from Tegra display code including the helper.
