# Research: sources/linux/drivers/pwm/pwm-ntxec.c

## Purpose
PWM child driver for Netronix embedded controllers used in e-book readers. It controls one EC-backed PWM output through parent regmap registers.

## Important APIs/Data Structures
- `struct ntxec_pwm` stores the parent `struct ntxec` pointer.
- Register definitions cover auto-off, enable, period, and duty bytes.
- `TIME_BASE_NS` is 125 ns and period/duty registers are 16-bit.
- PWM op is `.apply`; no `.get_state` is implemented.

## Control Flow
Probe reuses the parent OF node, allocates a one-channel chip, stores parent EC data, sets ops, and registers. Apply rejects inverted polarity, clamps period/duty to hardware maximum, converts to 125 ns ticks, and if enabled with nonzero duty writes period/duty bytes in interleaved high/high/low/low order, sets enable, and disables auto-off. Disabled or zero-duty requests write enable 0.

## Dependencies
Depends on Netronix EC MFD parent, parent regmap, platform child device, and PWM core.

## Integration Points
Registered as platform alias `ntxec-pwm`; PWM phandles resolve through the parent EC node because the child reuses it.

## Risks
Hardware state cannot be read back, so no get_state. Only normal polarity is supported. Period and duty cannot be changed atomically; interleaving reduces but does not remove transient inconsistent states. Writing zero duty while enabled has a hardware quirk, so the driver disables output instead.

## Test/Build Signals
Build with NTXEC MFD and PWM support. Runtime tests should cover max-period clamping, zero-duty disable workaround, auto-off register writes, normal-polarity validation, and parent OF-node reuse.
