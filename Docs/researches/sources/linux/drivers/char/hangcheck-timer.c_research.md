# Research: sources/linux/drivers/char/hangcheck-timer.c

## Purpose
Implements a watchdog-like timer that detects large scheduling delays by comparing expected timer cadence against `ktime_get_ns()`. It can dump tasks or reboot when latency exceeds a configured margin.

## Important APIs/data structures
- Module parameters: `hangcheck_tick`, `hangcheck_margin`, `hangcheck_reboot`, `hangcheck_dump_tasks`.
- Time state: `hangcheck_tsc`, `hangcheck_tsc_margin`.
- Timer callback: `hangcheck_fire()`.
- Module lifecycle: `hangcheck_init()`, `hangcheck_exit()`.

## Control flow
- `hangcheck_init()` computes an absolute nanosecond margin from `tick + margin`, snapshots current time, and arms `hangcheck_ticktock`.
- Each `hangcheck_fire()` compares current time against the previous schedule point; if the overshoot exceeds the margin it optionally dumps SysRq-T state and/or reboots.
- The callback always rearms the timer for the next `hangcheck_tick` interval and refreshes `hangcheck_tsc`.

## Dependencies
- Core timer subsystem, `ktime_get_ns()`, reboot API, and optional magic SysRq handling.
- Boot-time parameter parsing for built-in kernels via `__setup()`.

## Integration points
- Operates purely as a background kernel monitor; it exposes no device node.
- Uses SysRq task dumping and `emergency_restart()` as its escalation hooks.

## Risks
- False positives are possible on systems with long suspend/firmware stalls or intentional stop-the-world events.
- Reboot behavior is destructive when enabled.
- Detection is based on timer latency rather than proving a hard lockup root cause.

## Test/build signals
- Build signal: simple module with parameterized behavior.
- Runtime signals: `pr_crit` messages when margins are exceeded; optional SysRq-T output and reboot.
- No in-file tests; validation is parameter handling and expected timer rescheduling.
