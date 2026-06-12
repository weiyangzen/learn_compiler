# Research: sources/linux/include/linux/platform_data/dmtimer-omap.h

## Purpose
This header defines the platform interface for TI OMAP dual-mode timers. It exposes a function-table abstraction for requesting, programming, and reading OMAP timer instances.

## Important APIs/data structures
- `struct omap_dm_timer_ops` contains callbacks to request timers by device node, specific ID, or any free timer; free/enable/disable them; access IRQ and functional clock; start/stop; select clock source; program load/match/PWM/capture/prescaler; and read/write counter/status/capture values.
- `struct dmtimer_platform_data` adds OMAP1 timer-source setup, capability and errata flags, context-loss reporting, and a pointer to the ops table.

## Control flow
Platform code registers timer capabilities and an ops table. Timer clients request a timer, enable/configure it through the function pointers, start or stop counting/PWM/capture, then release it through the same abstraction.

## Dependencies
The header refers to `struct omap_dm_timer`, `struct device_node`, `struct platform_device`, `struct clk`, and `struct device`, expecting including code to provide full declarations.

## Integration points
OMAP timer implementation code provides the ops table, while clocksource, PWM, capture, and board code can use the abstracted timer methods through platform data.

## Risks
The function table is broad and weakly typed around capabilities; clients can call unsupported operations unless the provider enforces capability checks. Context-loss reporting and errata flags must reflect the SoC power behavior.

## Test/build signals
Build signals include all callback signatures matching timer implementation code. Runtime checks include request/free paths, IRQ retrieval, PWM/capture programming, counter reads, and context restore after low-power transitions.
