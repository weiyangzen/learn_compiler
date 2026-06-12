# Research: sources/linux/drivers/pwm/pwm-loongson.c

## Purpose
Loongson PWM driver for the Loongson PWM IP block. It provides a single MMIO PWM channel usable from OF or ACPI-style platforms.

## Important APIs/Data Structures
- `struct pwm_loongson_ddata` stores optional clock, MMIO base, and cached clock rate.
- Register definitions cover duty, period, and control bits including enable, reset, output enable, and invert.
- Helpers read/write registers, set polarity, enable/disable, and convert nanosecond timings to clock counts.
- PWM ops are `.apply` and `.get_state`; the chip is marked `atomic = true`.

## Control Flow
Probe allocates one PWM, maps the register resource, gets an optional already-enabled clock, takes an exclusive clock-rate reference when a clock exists, or falls back to the 50 MHz default for ACPI-style firmware, rejects clock rates above 1 GHz, marks the chip atomic, stores drvdata for PM, and registers. Apply disables immediately if requested, otherwise applies polarity, writes saturated 32-bit duty and period counts, and enables on transition from disabled. get_state reads duty, period, polarity, and enable registers and converts counts back to nanoseconds. Suspend returns `-EBUSY` if the PWM is enabled, otherwise disables the clock; resume prepares/enables it again.

## Dependencies
Depends on platform MMIO, clock framework when a clock is described, ACPI/OF matching, and PWM core.

## Integration Points
Integrates as platform driver `loongson-pwm` with OF compatible `loongson,ls7a-pwm` and ACPI ID `LOON0006`. Consumers rely on the driver to convert PWM core states into the IP block's low-pulse/period register model.

## Risks
Reconfiguring while running does not complete the current period and disabling is immediate. Disabled output is driven low independent of polarity. If both duty and period are zero the hardware outputs a constant low signal. ACPI fallback clock rate must match hardware or timing will be wrong. System suspend can fail if consumers leave the PWM enabled.

## Test/Build Signals
Build with Loongson platform, ACPI/OF, clk, PM, and PWM support. Runtime tests should verify OF and ACPI probe paths, optional-clock fallback accuracy, polarity bit behavior, saturated long periods, get_state roundtrip, suspend `-EBUSY`, and immediate disable semantics.
