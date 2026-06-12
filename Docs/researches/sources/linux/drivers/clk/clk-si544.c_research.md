# Research: sources/linux/drivers/clk/clk-si544.c

## Purpose
This file implements a Linux common-clock I2C driver for the Silicon Labs Si544 programmable oscillator. It exposes a single output clock with enable/disable state and arbitrary frequency programming across the device’s supported speed grade, using either a fine `delta_m` adjustment path or a full divider reprogramming path.

## Important APIs and data structures
- `struct clk_si544` holds the `clk_hw`, regmap, I2C client pointer, and speed-grade-dependent `max_freq`.
- `struct clk_si544_muldiv` represents the hardware programming model: feedback divider integer/fractional parts, high-speed divider, low-speed power-of-two divider, and signed `delta_m`.
- `si544_get_muldiv()` and `si544_set_muldiv()` read and write the core divider state.
- `si544_calc_muldiv()`, `si544_calc_center_rate()`, and `si544_calc_rate()` implement the device frequency math.
- Clock ops are exposed through `si544_clk_ops` with prepare, unprepare, is_prepared, recalc, determine, and set-rate support.

## Control flow
- `si544_probe()` allocates state, chooses the speed-grade max rate from match data, initializes regmap, forces page 0, registers one `clk_hw`, and publishes a simple OF clock provider.
- `si544_prepare()` and `si544_unprepare()` merely toggle the output enable bit through `si544_enable_output()`.
- `si544_recalc_rate()` reads current hardware settings and derives the resulting rate from divider and `delta_m` state.
- `si544_determine_rate()` only validates the requested rate against device min/max because the hardware can synthesize essentially any in-range frequency.
- `si544_set_rate()` first reads the current programming and checks whether the request is within the small `delta_m` adjustment window (about 950 ppm). If so, it updates only the delta field.
- Larger changes trigger a full reprovisioning flow: calculate new divider settings, save old output-enable state, disable output, clear `FCAL_OVR`, write delta and divider registers, trigger calibration with `MS_ICAL2`, sleep for calibration completion, and then restore output enable if it was previously on.

## Dependencies
- Linux common clock framework.
- I2C plus regmap with a small volatile-register policy.
- 64-bit math helpers for divider calculations and signed fractional adjustment.
- Device tree or I2C ID match data to choose the oscillator speed grade.

## Integration points
- OF compatibles are `silabs,si544a`, `silabs,si544b`, and `silabs,si544c`; I2C IDs carry the same speed-grade mapping.
- The clock name can come from `clock-output-names`, otherwise the DT node name is used.
- The driver exports exactly one clock through `of_clk_hw_simple_get`.

## Risks
- Full-rate changes intentionally disable the output during reprogramming; consumers that require glitchless behavior need to account for the brief outage.
- A failure after output disable but before successful divider write leaves hardware in an undefined state, and the code explicitly prefers leaving the output disabled rather than guessing recovery.
- The small-change heuristic depends on current hardware state being readable and coherent; corrupted registers can force unnecessary full recalibration.

## Test/build signals
- Entry is `module_i2c_driver(si544_driver)` with I2C and OF device tables.
- Runtime success signals are simple: successful probe, correct rate recalculation from hardware state, and no calibration/write errors during `set_rate`.
- There are no file-local selftests; calibration waits and regmap errors are the main operational diagnostics.
