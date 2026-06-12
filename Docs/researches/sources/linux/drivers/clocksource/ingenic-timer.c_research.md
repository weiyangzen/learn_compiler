# Research: sources/linux/drivers/clocksource/ingenic-timer.c

## Purpose
- Implements the Ingenic TCU block as a shared 16-bit clocksource plus per-CPU one-shot clockevents.
- Reuses free timer channels while leaving the remaining channels available for PWM users.

## Important APIs and Data Structures
- `struct ingenic_tcu` stores the regmap-backed TCU instance, chosen clocksource channel, PWM reservation mask, and a flexible array of per-CPU `struct ingenic_tcu_timer`.
- `struct ingenic_tcu_timer` couples one CPU, one hardware channel, one `clock_event_device`, and one clock.
- Important APIs are `device_node_to_regmap()`, `cpuhp_setup_state()`, `smp_call_function_single_async()`, `clocksource_register_hz()`, and `clockevents_config_and_register()`.

## Control Flow
- `ingenic_tcu_init()` matches SoC data, allocates the flexible timer array, computes the free-channel assignment from `ingenic,pwm-channels-mask`, and selects one extra channel for the clocksource.
- It initializes the shared clocksource with `ingenic_tcu_clocksource_init()`, then installs CPU hotplug callbacks so each online CPU gets its own requested IRQ and configured one-shot event device in `ingenic_tcu_setup_cevt()`.
- Interrupts arrive in `ingenic_tcu_cevt_cb()`, which stops the hardware channel and forwards the event handler back to the owning CPU asynchronously.

## Dependencies
- Depends on the TCU MFD register definitions, regmap, the Linux clock framework, CPU hotplug, SMP call-single infrastructure, and OF interrupt domain mapping.
- Also depends on the platform-driver side only for suspend/resume clock gating; the functional timer bring-up is done by the `TIMER_OF_DECLARE()` path.

## Integration Points
- Bound through multiple `TIMER_OF_DECLARE()` compatibles covering JZ47xx and X1000 parts.
- Exposes a built-in platform driver with PM hooks so the early-initialized singleton can be found again and its clocks gated during suspend.
- Registers `ingenic-timer` as the clocksource and installs per-CPU one-shot clockevents for all possible CPUs.

## Risks
- The clocksource is only 16-bit, so correct rate registration is critical to avoid wrap-related timekeeping issues.
- Channel allocation is derived from a bitmask and `num_possible_cpus()`, so bad DT masks can make the timer unusable even when the hardware exists.
- The singleton plus async IPI dispatch assumes one TCU services the machine and that IRQ affinity does not directly match the event handler CPU.

## Test/Build Signals
- Build-time signals are the five `TIMER_OF_DECLARE()` hooks plus `builtin_platform_driver_probe()`.
- Runtime diagnostics include `pr_crit()` messages for invalid PWM masks, clocksource bring-up failures, or CPU timer setup failures.
- PM integration is explicit through `suspend_noirq`/`resume_noirq`, which is a useful signal that clock ordering matters for correctness.
