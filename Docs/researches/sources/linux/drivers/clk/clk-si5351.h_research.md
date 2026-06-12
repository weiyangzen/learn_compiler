# Research: sources/linux/drivers/clk/clk-si5351.h

## Purpose
This header defines the Si5351 register map, clocking limits, and variant identifiers used by `clk-si5351.c`. It is the contract layer between the driver’s control logic and the device’s datasheet register layout.

## Important APIs and data structures
- Frequency and divider limit macros such as `SI5351_PLL_VCO_MIN/MAX`, `SI5351_MULTISYNTH_*`, and `SI5351_CLKOUT_*` encode the legal operating envelope used by rate-determination code.
- Register address macros such as `SI5351_PLL_INPUT_SOURCE`, `SI5351_CLKx_CTRL`, `SI5351_PLLA_PARAMETERS`, and `SI5351_CLK6_7_OUTPUT_DIVIDER` map driver logic to hardware locations.
- Bit definitions such as `SI5351_CLK_POWERDOWN`, `SI5351_CLK_INTEGER_MODE`, `SI5351_CLK_PLL_SELECT`, and `SI5351_OUTPUT_CLK_DIVBY4` capture important control semantics for outputs and multisynths.
- `enum si5351_variant` distinguishes the A, A3, B, and C device families and drives feature gating in probe and parent-selection code.

## Control flow
- The header itself has no runtime control flow, but its constants drive the branch structure in the implementation:
- PLL and multisynth determine-rate code uses the min/max macros to clamp target requests.
- Parent mux helpers use the `SI5351_PLL*_SOURCE` and `SI5351_CLK_INPUT_*` bits to route XTAL, CLKIN, and multisynth sources.
- Output programming uses the disable-state, drive-strength, and post-divider bit masks defined here.

## Dependencies
- The file is private to the driver implementation and depends only on standard C preprocessing.
- Its values are derived from the Si5351 datasheet and application-note register equations referenced in `clk-si5351.c`.

## Integration points
- Included directly by `sources/linux/drivers/clk/clk-si5351.c`.
- Closely aligned with Linux platform-data enums from `linux/platform_data/si5351.h`, which the `.c` file combines with these low-level register definitions.
- The variant enum is used to match OF/I2C device IDs to feature availability.

## Risks
- Any mismatch between these constants and the real datasheet layout would corrupt every read/modify/write path in the implementation.
- The limit macros are part of the driver’s policy surface; changing them alters rate-clamping behavior and may introduce regressions for edge frequencies.
- Several fields have subtle special cases, especially for multisynth6/7 and divide-by-4 mode, so incorrect header edits can break only a subset of outputs and be hard to spot.

## Test/build signals
- Build signal is straightforward: `clk-si5351.c` depends on these macros compiling consistently.
- There are no standalone tests here; validation comes indirectly from successful Si5351 probe, rate setting, and correct register programming in the implementation.
