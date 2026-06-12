# Research: sources/linux/drivers/devfreq/event/exynos-ppmu.c

## Purpose
`exynos-ppmu.c` exposes Exynos PPMU hardware as one or more devfreq event devices. It supports both PPMU v1 and v2 register layouts, discovers individual events from DT child nodes, and reports cycle counts plus read/write data counts for devfreq consumers.

## Important APIs/data structures
- `enum exynos_ppmu_type`: distinguishes legacy PPMU and PPMU v2.
- `struct exynos_ppmu`: owns the shared regmap, event descriptors, registered event devices, optional clock, and hardware type.
- Event discovery:
  - static `ppmu_events[]` mapping event-node names to counter IDs
  - `of_get_devfreq_events()` populating `struct devfreq_event_desc[]`
- Event ops:
  - v1: `exynos_ppmu_ops`
  - v2: `exynos_ppmu_v2_ops`
- Registration path:
  - `exynos_ppmu_parse_dt()`
  - `exynos_ppmu_probe()`

## Control flow
- Probe allocates driver state, maps MMIO into a regmap, fetches an optional `ppmu` clock, parses the `events` child node, allocates an array of `devfreq_event_dev *`, and registers one devfreq event device per recognized event child.
- Each descriptor shares the same backend state but carries its own name and `event_type`.
- `set_event()` for v1/v2:
  - enables the cycle counter and chosen performance counter
  - programs the event type for the chosen channel
  - resets counters and enables PPMU measurement
- `get_event()` for v1/v2:
  - disables PPMU
  - reads total cycle count and the selected event counter
  - stores the values in `struct devfreq_event_data`
  - disables the specific counters after capture
- `disable()` clears enabled counters and shuts the block down.
- Remove disables the optional PPMU clock.

## Dependencies
- Devfreq event core, DT parsing, regmap MMIO, platform driver core, suspend-related headers, and register definitions from `exynos-ppmu.h`.

## Integration points
- Event names and `event-data-type` properties come from DT child nodes under `events`.
- Exynos devfreq consumers resolve these event devices through the generic event framework.
- Matching uses `"samsung,exynos-ppmu"` and `"samsung,exynos-ppmu-v2"`.

## Risks
- Multiple logical events share one register block. Concurrent users of different event devices rely on framework-level enable sequencing and the driver’s programming model; overlapping sampling assumptions may be fragile.
- Unknown event-node names are only warned about and skipped, so DT mistakes can silently reduce coverage.
- Default event-type fallback differs between PPMU versions and channel IDs, which makes correctness sensitive to undocumented hardware encoding.

## Test/build signals
- Built via `CONFIG_DEVFREQ_EVENT_EXYNOS_PPMU`.
- Probe logs `new PPMU device registered` for each recognized event node, providing a direct runtime signal.
- Correct operation should show multiple registered devfreq-event devices under one physical PPMU node and stable load/total counts when queried.
