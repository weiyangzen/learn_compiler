# Research: sources/linux/drivers/devfreq/mtk-cci-devfreq.c

## Purpose
`mtk-cci-devfreq.c` manages MediaTek CCI frequency scaling with voltage tracking. It uses a passive devfreq policy driven by CPU frequency changes, while directly coordinating PLL reparenting and one or two regulators to keep core and SRAM voltages within SoC-specific safety windows.

## Important APIs/data structures
- `struct mtk_ccifreq_platform_data`: SoC voltage constraints such as min/max delta and regulator ceilings.
- `struct mtk_ccifreq_drv`: runtime state with clocks, regulators, intermediate voltage, current frequency, mutex, OPP notifier, and SoC data.
- Key functions:
  - `mtk_ccifreq_set_voltage()`
  - `mtk_ccifreq_target()`
  - `mtk_ccifreq_opp_notifier()`
  - `mtk_ccifreq_probe()`
- The profile itself only provides `target`; policy comes from `DEVFREQ_GOV_PASSIVE` with `CPUFREQ_PARENT_DEV`.

## Control flow
- Probe allocates state, resolves the CCI and intermediate clocks, fetches regulators, enables them, computes a conservative retry bound for voltage tracking, enables the CCI clock, and loads the OPP table.
- It derives an intermediate voltage from the OPP nearest the intermediate clock rate, then raises the domain to the highest OPP voltage before registering the passive devfreq device.
- `mtk_ccifreq_target()` handles a requested frequency transition by:
  - resolving the target OPP and voltage
  - scaling voltage up first if needed
  - reparenting CCI to an intermediate clock
  - programming the original PLL rate
  - reparenting back
  - scaling voltage down afterward if possible
- `mtk_ccifreq_set_voltage()` implements stepwise proc/sram tracking so the voltage delta stays within platform constraints.
- The OPP notifier updates regulator voltage if the current OPP’s voltage is adjusted at runtime.

## Dependencies
- Devfreq core, passive governor, PM OPP, clock framework, regulator API, OF matching.

## Integration points
- Parent policy comes from CPUFreq via the passive governor, not from local activity counters.
- SoC-specific tuning is supplied by OF match data for MT8183 and MT8186.
- OPP notification keeps regulator state synchronized with mutable OPP voltage data.

## Risks
- Voltage tracking is the critical safety path. Failure handling is careful, but bugs here can under- or over-volt the domain during transitions.
- Probe intentionally pre-raises to the highest OPP voltage before registering devfreq, which is safe but power-expensive until policy begins acting.
- If the passive governor cannot attach yet, probe returns deferral-like behavior through `devm_devfreq_add_device()` failure handling.

## Test/build signals
- Successful probe requires clocks, regulators, and OPP table availability.
- Runtime validation includes correct parent-clock reparenting during transitions, balanced regulator enable/disable behavior on remove, and passive tracking of CPU-driven frequency changes.
