# Research: sources/linux/tools/thermal/tmon/pid.c

## Purpose
This file implements the PID-like thermal controller used by `tmon` to adjust a cooling device state based on sampled temperature and a target temperature.

## Important APIs/Data Structures
Global `struct pid_params p_param` stores controller constants and output. Static `xk_1` and `xk_2` hold previous temperature samples. Public functions are `init_thermal_controller()`, `controller_reset()`, and `controller_handler()`.

## Control Flow
Initialization copies global UI/config values (`ticktime`, `target_temp_user`) into PID parameters and sets fixed gains. `controller_handler()` computes error, resets control if safely below target, otherwise computes proportional, integral, and derivative terms using the type-C equation, clamps output between configured limits, stores `p_param.y_k`, and calls `set_ctrl_state()` with the absolute rounded output.

## Dependencies
It depends on `tmon.h` for globals and constants such as `ticktime`, `target_temp_user`, `LIMIT_HIGH`, `LIMIT_LOW`, and `set_ctrl_state()`. It also uses syslog and math (`fabs`, `lround`).

## Integration Points
Linked into `tmon` by the Makefile. It drives cooling-device writes implemented in `sysfs.c`, tying controller output to sysfs `cur_state`.

## Risks
The previous sample update sets `xk_1 = xk` then `xk_2 = xk_1`, so both become the current sample; that weakens the derivative history. Fixed gains may be unsuitable across platforms. Output clamping uses negative limits and may be non-obvious to maintain.

## Test/Build Signals
Build success requires libm linkage. Runtime signals are syslog PID messages and observable changes to controlled cooling-device state as temperatures approach/exceed the target.
