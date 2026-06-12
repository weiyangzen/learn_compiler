# Research: sources/linux/drivers/regulator/vctrl-regulator.c

## Purpose
This file implements a virtual voltage-controlled regulator. It maps a consumer-facing output-voltage range onto a real control supply and optionally steps downward transitions to respect an over-voltage-protection threshold and slew-rate limit.

## Important APIs and Data Structures
- `struct vctrl_data` stores the registered regulator, descriptor, enable cache, OVP settings, control/output ranges, voltage table, and current selector.
- `struct vctrl_voltage_ranges` models the linear relationship between control and output voltage.
- `struct vctrl_voltage_table` maps discrete control-supply voltages to output voltages and precomputed OVP-safe downward selectors.
- `vctrl_ops_cont` handles continuous control supplies through get/set voltage callbacks.
- `vctrl_ops_non_cont` handles discrete control supplies through selector, list, and iterate-map callbacks.

## Control Flow
Probe parses DT properties for output range, control range, OVP threshold, and minimum slew-down rate. It obtains the `ctrl` supply, decides whether the control supply is continuous or discrete, initializes a filtered/sorted voltage table for discrete supplies, derives the starting selector from the current control voltage, releases the temporary consumer handle, and registers a regulator whose core-managed supply is also named `ctrl`.

For continuous supplies, `vctrl_set_voltage()` directly maps requested output voltage to control voltage for rising transitions or when OVP is disabled. For falling transitions with OVP enabled, it walks downward in bounded voltage drops and sleeps according to `min_slew_down_rate`.

For discrete supplies, `vctrl_set_voltage_sel()` either jumps upward directly or walks downward through precomputed OVP-safe selectors, updating the control supply at each step.

## Dependencies
- Device tree properties `regulator-min-microvolt`, `regulator-max-microvolt`, `ctrl-voltage-range`, optional `ovp-threshold-percent`, and optional `min-slew-down-rate`.
- A regulator supply named `ctrl`.
- Regulator internal APIs from `internal.h`, including `regulator_set_voltage_rdev()` and `regulator_get_voltage_rdev()`.
- Sorting support for the generated voltage table.

## Integration Points
- OF compatible is `vctrl-regulator`.
- The driver appears as a regulator provider while internally consuming another regulator as its control input.
- It relies on the regulator core's managed supply linkage after dropping the explicit probe-time consumer.
- Board constraints define the virtual output range used for consumer-visible requests.

## Risks
- In the discrete downward path, `vctrl->sel` is assigned `next_sel` before computing the delay expression, so the delay calculation subtracts the same table entry and may sleep for zero time.
- If the initial control voltage is within range but not equal to any table entry, the selector remains at its default value.
- OVP stepping relies on integer percentage math and can be conservative or insufficient near small voltage deltas.
- Use of regulator internal APIs ties this driver to regulator core implementation details.

## Test and Build Signals
- Build requires regulator core internals, OF regulator parsing, and sorting support.
- DT validation should reject zero slew rate, OVP without slew rate, invalid control ranges, and missing voltage properties.
- Runtime tests should cover continuous and discrete control supplies, rising transitions, falling transitions with OVP, and restore behavior after a failed control-supply update.
- Timing tests should verify actual delays on discrete downward transitions because of the selector-delay risk noted above.
