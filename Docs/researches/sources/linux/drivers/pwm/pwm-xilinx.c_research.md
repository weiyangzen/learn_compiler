# Research: sources/linux/drivers/pwm/pwm-xilinx.c

## Purpose
This file implements a PWM provider using the Xilinx LogiCORE IP AXI Timer block. It treats the paired timer counters as one PWM channel, programs timer load registers for period and duty, and binds only to timer instances that expose `#pwm-cells` and are configured with two timers.

## Important APIs and Data Structures
- `struct xilinx_timer_priv` is shared through `clocksource/timer-xilinx.h` and carries the regmap, clock, and maximum counter value.
- `xilinx_timer_tlr_cycles()` converts a cycle count into a timer load register value, respecting up/down counting via `TCSR_UDT`.
- `xilinx_timer_get_period()` converts a timer load register value back to nanoseconds.
- `TCSR_PWM_SET`, `TCSR_PWM_CLEAR`, and `TCSR_PWM_MASK` define the timer control bits required for supported PWM mode.
- `xilinx_timer_pwm_enabled()` validates whether both timers are in the exact supported running mode.
- `xilinx_pwm_ops` provides `.apply` and `.get_state`.
- `xilinx_pwm_regmap_config` defines a 32-bit little-endian MMIO regmap.

## Control Flow
`xilinx_pwm_probe()` first checks for `#pwm-cells`; if absent, the same compatible is treated as a plain timer and this PWM driver declines the device. It allocates one PWM channel, maps registers through regmap, rejects `xlnx,one-timer-only`, reads `xlnx,count-width` or defaults to 32 bits, gets and enables `s_axi_aclk`, locks the clock rate exclusively, and registers the PWM chip.

`xilinx_pwm_apply()` rejects non-normal polarity, converts requested period and duty from nanoseconds to clock cycles, clamps to the representable counter range, rejects periods below two cycles, and prevents a 100% duty request from becoming a constant low output by reducing it by one cycle. It writes `TLR0` for period and `TLR1` for duty. If enabling from an unsupported or stopped state, it loads both timers and starts them together using `ENALL`; if disabling, it clears both control registers. `xilinx_pwm_get_state()` reads both load and control registers, converts them to period and duty, reports enabled only when the exact supported PWM bit pattern is present, and maps equal period/duty back to 0% duty.

## Dependencies
The driver depends on the PWM core, platform bus, OF properties, the common Xilinx timer register definitions, regmap-mmio, and the common clock framework. It also depends on stable clock rate semantics because period calculations are cached only in hardware registers; probe uses `devm_clk_rate_exclusive_get()` to prevent later clock-rate changes.

## Integration Points
The OF compatible is `xlnx,xps-timer-1.00.a`, shared with other timer uses. The presence of `#pwm-cells` selects PWM behavior. The driver publishes a single PWM channel to consumers. It interacts with bootloader state through `.get_state()` and by checking whether both counters are already in a supported PWM configuration before deciding whether a full reload/start sequence is needed.

## Risks
- The file documents a possible transient bad cycle when period and duty are both changed near an auto-reload boundary.
- The implementation cannot truly output 100% duty and rounds it down by one cycle.
- Only normal polarity is supported; inverted requests return `-EINVAL`.
- Disabled output is always low.
- The same compatible can represent non-PWM timer users, so incorrect device-tree properties can lead to probe refusal or timer/PWM binding ambiguity.

## Test and Build Signals
Build coverage requires the PWM driver, Xilinx timer definitions, regmap, OF, and clock APIs. Probe testing should cover missing `#pwm-cells`, `xlnx,one-timer-only = 1`, invalid counter widths, and unavailable `s_axi_aclk`. Runtime tests should verify `.get_state()` after bootloader-configured PWM, period/duty rounding at 8-, 16-, and 32-bit widths, disabled-low behavior, 0% and near-100% duty requests, and rejection of inverted polarity.
