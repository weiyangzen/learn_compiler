# Research: sources/linux/drivers/clocksource/timer-versatile.c

## Purpose
This is a minimal `sched_clock` driver for ARM Versatile/VExpress system registers. It does not expose a full clocksource or clockevent, only a fast 24 MHz readout for scheduler timestamps.

## Important APIs/Data Structures
- Global `versatile_sys_24mhz` stores the MMIO pointer to the counter register.
- `versatile_sys_24mhz_read()` returns the 32-bit register value directly.
- `versatile_sched_clock_init()` maps the sysreg block and registers `sched_clock`.

## Control Flow
- The `TIMER_OF_DECLARE` hooks for `arm,vexpress-sysreg` and `arm,versatile-sysreg` both call `versatile_sched_clock_init()`.
- Init maps resource 0, clears the OF populated flag on the node, points to `SYS_24MHZ`, and registers a 32-bit 24 MHz scheduler clock.

## Dependencies
- OF address mapping, MMIO access, and `sched_clock_register()`.

## Integration Points
- Early boot timer framework via `TIMER_OF_DECLARE`.
- Clears `OF_POPULATED`, which allows later consumers of the same node to probe instead of being blocked by this early init path.

## Risks
- No error recovery beyond returning `-ENXIO` on map failure.
- The code assumes the register is always present at offset `0x05c` for both compatibles.
- Only `sched_clock` is provided, so generic timekeeping must come from elsewhere.

## Test/Build Signals
- Very small early-init surface: success is effectively `sched_clock` registration without logs.
- No module or probe path; validation is platform boot behavior rather than standalone driver tests.
