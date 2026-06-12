# Research: sources/linux/drivers/devfreq/event/exynos-nocp.c

## Purpose
`exynos-nocp.c` implements an Exynos NoC probe as a devfreq event provider. It programs hardware counters to measure bus byte activity versus elapsed cycles, then exposes those readings through the generic devfreq-event framework.

## Important APIs/data structures
- `struct exynos_nocp`: owns the event device, descriptor, regmap, optional clock, and backing `struct device`.
- `exynos_nocp_ops`: event-provider callbacks with `set_event()` and `get_event()`.
- Registration path:
  - `exynos_nocp_parse_dt()`
  - `exynos_nocp_probe()`
  - `devm_devfreq_event_add_edev()`
- Hardware-facing helpers rely on register definitions from `exynos-nocp.h`.

## Control flow
- Probe allocates `struct exynos_nocp`, parses MMIO and optional clock, initializes a regmap over the register window, and registers a devfreq event device whose name is the DT node full path.
- `exynos_nocp_set_event()` reinitializes the probe:
  - disables statistics
  - sets dump/alarm configuration
  - selects event sources for four counters
  - enables statistics and global collection
- `exynos_nocp_get_event()` reads four counter registers, then assembles:
  - `load_count` from counters 0 and 1
  - `total_count` from counters 2 and 3
- On configuration failure, the driver attempts to reset the probe by clearing `STATEN`.
- Remove only disables the optional clock if it had been prepared.

## Dependencies
- Devfreq event core, platform driver model, DT address parsing, regmap MMIO, optional clock support.
- Build-time register constants come from `exynos-nocp.h`.

## Integration points
- Consumers reference the event device by DT phandle or descriptor name through the devfreq-event core.
- Exynos bus-frequency drivers can use the produced load/total counters as governor input.

## Risks
- The optional clock is fetched but this file does not actively gate it during event operations; it assumes probe/remove lifetime management or always-on hardware behavior.
- Counter packing is hardware-specific and assumes the low/high halves map exactly as combined here.
- Error recovery only partially resets state by clearing `STATEN`, so misprogrammed alarm/source fields may persist until reprobe.

## Test/build signals
- Built via `CONFIG_DEVFREQ_EVENT_EXYNOS_NOCP`.
- Successful runtime signals are a registered devfreq-event device and nonzero `load_count`/`total_count` returned to consumers.
- The `module_platform_driver()` registration and OF match on `"samsung,exynos5420-nocp"` show DT-based probe is the intended entry path.
