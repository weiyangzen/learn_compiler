# Research: sources/linux/arch/xtensa/kernel/time.c

**Purpose**
Implements Xtensa timer, clocksource, clockevent, and delay calibration support using the cycle counter (`ccount`) and Linux timer interrupt.

**Important APIs/Data Structures**
- Global/exported `ccount_freq`.
- Clocksource callbacks `ccount_read()` and `ccount_sched_clock_read()`.
- Per-CPU `struct ccount_timer` with event callbacks for next-event, shutdown, and oneshot mode.
- `local_timer_setup()`, `time_init()`, and optional `calibrate_delay()`.

**Control Flow**
Boot code initializes OF clocks, calibrates or hardcodes `ccount_freq`, registers the `ccount` clocksource and sched_clock, configures the boot CPU local timer, requests the timer IRQ, and probes generic timers. Each timer interrupt re-arms the Linux timer register and invokes the clockevent handler. Secondary CPUs call `local_timer_setup()` to register per-CPU clockevent devices.

**Dependencies**
- Linux clocksource/clockevent/sched_clock/IRQ frameworks.
- Xtensa timer special-register helpers and `platform_calibrate_ccount()` fallback.
- Optional OF clock lookup for `cdns,xtensa-cpu`.

**Integration Points**
- Used directly by SMP secondary bring-up in `kernel/smp.c`.
- Boot sequencing comes from `kernel/setup.c` and platform calibration hooks from board setup files.

**Risks**
- Timer shutdown is implemented via IRQ masking only; imbalance in enable/disable nesting can wedge clockevents.
- Incorrect `ccount_freq` calibration poisons scheduler timing, delays, and BogoMIPS simultaneously.
- The next-event programming race checks wraparound with a minimal `-ETIME` heuristic.

**Test/Build Signals**
- Build signal: optional frequency calibration path depends on `CONFIG_XTENSA_CALIBRATE_CCOUNT` and `CONFIG_OF`.
- Runtime signal: prints CPU frequency and delay calibration messages during boot, and request_irq failures emit explicit errors.
