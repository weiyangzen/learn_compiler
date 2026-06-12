# Research: sources/linux/drivers/pwm/pwm-axi-pwmgen.c

## Purpose
`pwm-axi-pwmgen.c` drives the Analog Devices AXI PWM generator IP. It uses the PWM core's waveform API to support period, duty, and duty offset registers per channel.

## Important APIs/Data Structures
- `struct axi_pwmgen_ddata` stores the regmap and PWM clock rate.
- `struct axi_pwmgen_waveform` is the hardware representation: period, duty, and offset counts.
- Waveform callbacks implement round-to-hardware, round-from-hardware, read, and write.
- `axi_pwmgen_setup()` verifies the IP magic value, version, reset/config bits, and channel count.

## Control Flow
Probe maps MMIO, initializes a 32-bit regmap, validates the core, allocates a PWM chip with the hardware-reported channel count, enables AXI and optional external clocks, locks the PWM clock rate, validates it, marks the chip atomic, and registers it. Writes update period/duty/offset registers for one channel and then write `LOAD_CONFIG` to make shadowed settings active.

## Dependencies
The driver depends on ADI AXI common version macros, regmap MMIO, clock framework support, OF platform binding, and waveform support in `core.c`.

## Integration Points
It binds to `adi,axi-pwmgen-2.00.a`. Consumers can use either traditional PWM state conversion or the character device waveform ioctls exposed by the core because the driver supplies waveform callbacks.

## Risks
Writing `LOAD_CONFIG` resynchronizes all enabled channels and can affect unrelated consumers. Only normal polarity is modeled. Very short periods round up to one hardware count and return the positive rounding signal. The read path includes a FIXME-style uncertainty about offset behavior when offset exceeds period.

## Test/Build Signals
Build requires `CONFIG_PWM_AXI_PWMGEN` with regmap MMIO. Runtime tests should verify magic/version rejection, channel count detection, clock-rate validation, waveform round-trip behavior, exact waveform failure through the core, offset programming, and multi-channel resynchronization effects.
