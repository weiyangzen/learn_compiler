# Research: sources/linux/drivers/devfreq/governor_passive.c

## Purpose
`governor_passive.c` implements the immutable passive devfreq governor. Instead of measuring local load, it derives the target frequency from a parent CPUFreq policy or another parent devfreq device, either through required-OPP mappings or simpler interpolation rules.

## Important APIs/data structures
- `struct devfreq_cpu_data`: cached per-policy CPU metadata including current/min/max frequency and CPU OPP table.
- `struct devfreq_passive_data`: consumed from `devfreq->data`; expected fields here include `parent`, `parent_type`, `get_target_freq`, notifier block, and CPU-data list.
- Key helpers:
  - `get_target_freq_by_required_opp()`
  - `get_target_freq_with_cpufreq()`
  - `get_target_freq_with_devfreq()`
  - notifier registration/unregistration helpers for CPUFreq and devfreq parent modes
- Governor object: `devfreq_passive` with `DEVFREQ_GOV_FLAG_IMMUTABLE`.

## Control flow
- On `DEVFREQ_GOV_START`, the governor records `this = devfreq` and registers either:
  - a CPUFreq transition notifier for `CPUFREQ_PARENT_DEV`, or
  - a devfreq transition notifier for `DEVFREQ_PARENT_DEV`
- CPUFreq mode builds a list of unique related CPU policies, captures their OPP tables and bounds, then triggers an initial `devfreq_update_target()`.
- Target selection order:
  - if `p_data->get_target_freq` exists, delegate entirely to it
  - else derive from parent devfreq required-OPP mapping or table-index interpolation
  - else derive from CPUFreq required-OPP mapping or percent-of-range interpolation
- Notifier callbacks react immediately to parent transitions:
  - CPUFreq `POSTCHANGE` updates child frequency after parent change
  - devfreq notifier updates on prechange for downward transitions and postchange for upward ones
- On `DEVFREQ_GOV_STOP`, it unregisters the notifier and frees cached CPU metadata.

## Dependencies
- Devfreq core, CPUFreq, PM OPP required-OPP translation, cpumask/policy helpers, notifier infrastructure.

## Integration points
- Used by child devfreq drivers that should track another performance domain rather than local utilization.
- Commonly paired with bus/interconnect or fabric drivers whose performance should follow CPU or memory scaling.

## Risks
- CPUFreq mode assumes policy information is available for all possible CPUs during setup; missing policy objects cause probe deferral or partial behavior.
- Interpolation is only a fallback. If required OPP relationships are absent, matching by percent-of-range or table index can be coarse and hardware-specific.
- Parent notifier timing is subtle: update-before-downshift and update-after-upshift is intentional to preserve dependent-domain ordering.

## Test/build signals
- Registered via `subsys_initcall()` and removable as a module.
- The immutable flag is a strong semantic signal: userspace governor switching should reject transitions to or from passive.
- Runtime validation comes from successful notifier registration and child frequency tracking without local polling.
