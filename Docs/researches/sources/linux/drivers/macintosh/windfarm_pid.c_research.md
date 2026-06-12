# Research: sources/linux/drivers/macintosh/windfarm_pid.c

## Purpose
`windfarm_pid.c` provides reusable PID algorithms for Windfarm thermal policy drivers. It implements a generic single-input PID controller and a CPU-specific controller that combines power and temperature feedback.

## Important APIs/Data Structures
The exported APIs are `wf_pid_init()`, `wf_pid_run()`, `wf_cpu_pid_init()`, and `wf_cpu_pid_run()`. They operate on `struct wf_pid_state`, `struct wf_pid_param`, `struct wf_cpu_pid_state`, and `struct wf_cpu_pid_param` from `windfarm_pid.h`. All calculations use fixed-point integer gains and clamp outputs between configured min/max limits.

## Control Flow
Initialization zeroes state, copies parameters, and marks the first run. `wf_pid_run()` computes current error against `itarget`, maintains circular sample/error histories, derives integral and derivative terms, computes a scaled target, optionally adds it to the previous target, clamps, and returns it. `wf_cpu_pid_run()` computes power error against `pmaxadj`, integrates that to adjust thermal target below `tmax`, then combines temperature derivative and proportional terms to move the fan target.

## Dependencies
The file depends on kernel integer types, `string.h`, module export support, and `windfarm_pid.h`.

## Integration Points
Machine policy files initialize PID state from hard-coded tables, SMU SDB partitions, SAT partitions, or MPU EEPROM data. The returned targets are passed to Windfarm controls for RPM/PWM fan or pump speed.

## Risks
Callers must bound `history_len` before initialization; the implementation trusts it and indexes fixed-size arrays. Fixed-point shifts (`>> 36`, `>> 20`) are sensitive to parameter scale. Busy or noisy sensors can cause abrupt targets unless policy code applies smoothing or target correction.

## Test/Build Signals
Build validation requires all exported symbols to resolve for policy modules. Unit-style tests would feed deterministic samples and assert first-run history seeding, min/max clamping, additive behavior, and CPU PID response to temperature and power changes. Runtime signals are stable fan targets without overflow or array overrun warnings.
