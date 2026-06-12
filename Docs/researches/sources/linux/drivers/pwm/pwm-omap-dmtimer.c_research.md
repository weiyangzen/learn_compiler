# Research: sources/linux/drivers/pwm/pwm-omap-dmtimer.c

## Purpose
OMAP dual-mode timer PWM driver. It wraps one OMAP DM timer as a PWM controller using overflow and match events to generate the waveform.

## Important APIs/Data Structures
- `struct pwm_omap_dmtimer_chip` stores the DM timer pointer, operation table, and timer platform device.
- Helpers compute clock cycles, start timer from `DM_TIMER_LOAD_MIN`, detect enable/polarity, configure load/match registers, and apply polarity.
- PWM ops are implemented around OMAP timer platform callbacks.

## Control Flow
Probe locates/requests a DM timer through OMAP platform data, allocates one PWM chip, configures timer source/PWM mode, and registers. Apply handles disabled requests by stopping the timer, handles active polarity changes by stopping/restarting around polarity programming, computes load/match from requested period/duty and functional clock rate, writes timer registers, and starts the timer when enabled. Remove unregisters and releases the timer device.

## Dependencies
Depends on OMAP DM timer APIs (`timer-ti-dm.h`, `dmtimer-omap.h`), OF/platform timer lookup, runtime PM via timer callbacks, clock framework, and PWM core.

## Integration Points
This driver bridges the generic PWM framework to the OMAP timer subsystem. Board/DT data must reserve a suitable DM timer for PWM use.

## Risks
Stopping is abrupt and does not complete the current period. Changing duty and period while running can produce a mixed-cycle waveform. Polarity cannot change while active without abrupt restart. Very short periods or missing timer clock return errors. Timer resource sharing with clocksource/other clients must be avoided.

## Test/Build Signals
Build with OMAP DM timer and PWM support. Runtime tests should cover timer acquisition/release, min period validation, duty clamping, polarity changes while active, stop/start behavior, and functional clock failures.
