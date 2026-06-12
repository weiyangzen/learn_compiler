# Research: sources/linux/drivers/clocksource/timer-ti-dm-systimer.c

## Purpose
This file chooses and initializes TI dual-mode timers for system timekeeping roles: global clockevent, optional clocksource, and a DRA7-specific per-CPU clockevent fallback.

## Important APIs/Data Structures
- `struct dmtimer_systimer` stores the mapped registers, discovered offset layout, clocks, and rate.
- `struct dmtimer_clockevent` and `struct dmtimer_clocksource` embed Linux clockevent/clocksource objects plus timer state.
- Selection state is tracked globally in `counter_32k`, `clocksource`, and `clockevent`.
- Key helpers: `dmtimer_systimer_select_best()`, `dmtimer_clkevt_init_common()`, `dmtimer_clocksource_init()`, and `dmtimer_systimer_setup()`.

## Control Flow
- Early timer declarations for multiple compatibles all route to `dmtimer_systimer_init()`.
- First-time selection checks for a separate 32 kHz counter, prefers always-on timers with DT properties `ti,no-reset-on-init` and `ti,no-idle`, applies board quirks, and assigns addresses for clockevent versus clocksource duties.
- `dmtimer_systimer_setup()` maps the timer, enables clocks, applies assigned-clock defaults, detects v1/v2 register layout, resets the block, and enables it.
- Clockevent path installs an IRQ handler, programs periodic or oneshot mode, and may add suspend/resume hooks on AM33xx/AM43.
- Clocksource path starts a free-running auto-reload counter and registers the first one as `sched_clock`.
- On DRA7 without a usable architected timer, `dmtimer_percpu_quirk_init()` binds specific timers to CPUs 0 and 1 and enables them through CPU hotplug.

## Dependencies
- OF, clock, IRQ, sched_clock, CPU hotplug, `clocksource/timer-ti-dm.h`, and TI `ti-sysc` bindings.
- Closely depends on the separate `timer-ti-32k.c` driver for counter-availability detection.

## Integration Points
- Uses DT policy properties heavily: `ti,timer-alwon`, `ti,timer-secure`, `ti,timer-dsp`, `ti,timer-pwm`, `ti,no-reset-on-init`, `ti,no-idle`, and assigned clocks.
- Registers with generic clocksource/clockevent frameworks and the CPU hotplug framework.

## Risks
- Timer selection is heuristic and DT-dependent; incomplete DT properties can make the wrong timer look eligible or force noisy fallback behavior.
- Suspend/resume handling is SoC-specific and asymmetric between clockevent and clocksource paths.
- DRA7 per-CPU assignment is hard-coded by physical address, which is brittle if platform descriptions diverge.

## Test/Build Signals
- Early registration via multiple `TIMER_OF_DECLARE` entries.
- Logs identify the chosen timer role and rate, which is the main observable correctness signal.
- Initialization code contains explicit quirk handling for AM43, OMAP3 Beagle AB4, and DRA7, indicating platform-specific validation expectations.
