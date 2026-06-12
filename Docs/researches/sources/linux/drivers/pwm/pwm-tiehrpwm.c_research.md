# Research: sources/linux/drivers/pwm/pwm-tiehrpwm.c

## Purpose
This driver supports TI EHRPWM hardware with two PWM outputs sharing a time-base period register. It programs time-base, compare, and action-qualifier registers and supports normal and inverted polarity.

## Important APIs and Data Structures
`struct ehrpwm_pwm_chip` stores functional clock rate, MMIO base, per-channel cached period cycles, time-base clock, and saved `struct ehrpwm_context`. The context captures TBCTL, TBPRD, CMPA/B, AQCTLA/B, AQSFRC, and AQCSFRC. Helper `set_prescale_div()` selects the EHRPWM clock divider pair.

## Control Flow
Probe gets the functional clock and `tbclk`, maps registers, prepares `tbclk`, registers two PWM channels, and enables runtime PM. Apply runs under `guard(pm_runtime_active)`, disables before polarity change if needed, disables when requested, or configures period/duty/polarity. Configuration enforces a shared period across both channels, selects prescaler, writes TBCTL/TBPRD, chooses CMPA or CMPB, sets action-qualifier rules, and enables up-count mode. Enable releases forced-low action qualifier and enables `tbclk`; disable forces output low, switches force mode to immediate, disables `tbclk`, and releases runtime PM.

## Dependencies
The driver depends on platform MMIO, two clock inputs, runtime PM guard helpers, OF matching, simple PM ops, and the PWM core.

## Integration Points
OF compatibles are `ti,am3352-ehrpwm` and `ti,am33xx-ehrpwm`. System suspend/resume saves/restores registers and adjusts runtime PM for channels that were enabled. The module registers as platform driver `ehrpwm`.

## Risks
Both outputs share `TBPRD`; conflicting requested periods fail unless the conflict is only with the same channel being reconfigured. A probable obsolete-binding fallback checks `ti,am33xx-ecap` in this EHRPWM driver, so old EHRPWM DT compatibility should be reviewed. There is no `.get_state()`.

## Test and Build Signals
Tests should cover two-channel shared-period conflicts, polarity switching while enabled, suspend/resume context restore, `tbclk` prepare/enable balance, and boundary values around one-second period and 16-bit period limits.
