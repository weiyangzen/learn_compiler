# Research: sources/linux/include/rv/ha_monitor.h

## Purpose
`ha_monitor.h` extends deterministic automata monitors into hybrid automata monitors by adding environment variables, clock/invariant helpers, constraint checking, timer handling, and environment-aware error tracing.

## Important APIs/Data Structures
The header expects `struct ha_monitor` to contain `struct da_monitor da_mon` as its first field and asserts that layout. It defines environment macros `ENV_MAX`, `ENV_MAX_STORED`, and `envs`, invalid sentinel `ENV_INVALID_VALUE`, and timer controls through `HA_TIMER_TYPE`.

Important helpers include `to_ha_monitor()`, `model_get_env_name()`, `ha_monitor_reset_all_stored()`, `ha_monitor_init_env()`, `ha_monitor_reset_env()`, `ha_monitor_env_invalid()`, `ha_get_env_string()`, `ha_monitor_handle_constraint()`, `__ha_monitor_timer_callback()`, clock helpers for ns and jiffy domains, invariant conversion helpers, and timer setup/start/cancel helpers for timer wheel or hrtimer modes.

The monitor implementation must provide `ha_get_env()` and `ha_verify_constraint()`. It may define `HA_CLK_NS`, `HA_TIMER_WHEEL`, `HA_TIMER_HRTIMER`, or no timer use.

## Control Flow
Before including `da_monitor.h`, this header wires HA behavior into DA hooks: initialization resets environment and sets up timers, reset cancels timers, and every DA transition calls `ha_monitor_handle_constraint()`. If the transition table allows the event but the environment constraint fails, the monitor reacts, traces the environment string, and the DA layer resets it.

Timer callbacks represent invariant expiry without an event. They read the current state, format environment values, react with event `"none"`, trace an environment error, and reset the embedded DA monitor.

## Dependencies
The header depends on `rv/automata.h`, `rv/da_monitor.h`, `linux/seq_buf.h`, kernel timers/hrtimers/jiffies/ktime helpers, and generated model environment metadata. It shares DA monitor dependencies through inclusion.

## Integration Points
Generated HA monitors include this file to reuse all DA monitor storage modes while adding generated environment access and constraint logic. Tracepoints named `trace_error_env_<MONITOR_NAME>` are used in addition to DA event/error tracepoints. Per-object and per-task targeting reuses DA target ID helpers.

## Risks
Environment storage uses two representations for clocks: guard timestamps and invariant expiration timestamps. Switching incorrectly between them can produce false violations or missed violations. Timer mode must match monitor needs; with `HA_TIMER_NONE`, start-timer helpers are intentionally unavailable. `ENV_BUFFER_SIZE` limits formatted environment strings.

## Test/Build Signals
Build signals include the static layout assertion, generated environment names, timer-mode-specific APIs, and required monitor-supplied functions. Runtime signals include constraint failures producing environment traces, timer expiry resets, correct ns/jiffy clock behavior, and invariant tests around reset/start transitions.
