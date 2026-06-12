# Research: sources/linux/drivers/pwm/pwm-tiecap.c

## Purpose
This driver supports TI ECAP hardware in APWM mode as a single PWM channel. It programs CAP registers for period and duty, manages polarity through ECCTL2, and saves/restores context across suspend.

## Important APIs and Data Structures
`struct ecap_pwm_chip` stores clock rate, MMIO base, and saved `struct ecap_context`. The context caches CAP3, CAP4, and ECCTL2. Register helpers are direct `readw`, `writew`, `readl`, and `writel` calls.

## Control Flow
Probe gets the functional clock, including an obsolete binding fallback to the parent for `ti,am33xx-ecap`, stores the clock rate, maps registers, registers one PWM, and enables runtime PM. Apply disables before polarity changes, rejects periods over one second, configures active or shadow CAP registers depending on whether the PWM is running, sets APWM/sync bits, and enables or disables the counter/output with runtime PM.

## Dependencies
The driver depends on platform MMIO, common clocks, runtime PM, OF matching, simple PM ops, and the PWM core.

## Integration Points
OF compatibles are `ti,am3352-ecap` and obsolete `ti,am33xx-ecap`. The driver integrates with system suspend/resume by saving ECAP registers and adjusting runtime PM usage if the PWM was enabled.

## Risks
When disabled, the PWM pin becomes input according to the source comment, so external wiring controls observed level. The driver uses shadow registers while enabled to allow the current PWM period to complete, but inactive configuration writes active registers directly. There is no `.get_state()`.

## Test and Build Signals
Runtime validation should include polarity changes while enabled, suspend/resume restoration, obsolete binding clock fallback, period limit rejection, and runtime PM usage balance.
