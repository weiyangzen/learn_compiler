# Research: sources/linux/drivers/macintosh/windfarm_pid.h

## Purpose
`windfarm_pid.h` declares the shared parameter and state contracts for Windfarm PID control. It is the interface between generic PID math in `windfarm_pid.c` and the platform-specific thermal policy modules.

## Important APIs/Data Structures
`struct wf_pid_param` describes a single-input PID loop: sample interval, history length, additive mode, derivative/proportional/reset gains, input target, and output min/max. `struct wf_pid_state` stores first-run state, circular sample/error buffers, and current target. `struct wf_cpu_pid_param` adds CPU-specific power and temperature limits (`pmaxadj`, `ttarget`, `tmax`), and `struct wf_cpu_pid_state` stores power/error histories plus two temperature samples.

## Control Flow
This header has no runtime control flow beyond declarations. Including modules fill parameter structures from board data, call initialization, then call the run function once per policy tick to update setpoints.

## Dependencies
It assumes Linux integer type definitions, especially `s32`, are already available through including source files. It exports only prototypes and structure definitions.

## Integration Points
All listed Windfarm policy drivers include this header. The max history constants (`WF_PID_MAX_HISTORY`, `WF_CPU_PID_MAX_HISTORY`) define the bounds that callers must respect when importing history lengths from firmware tables.

## Risks
The contract relies on callers clamping `history_len`; not every policy source performs the same defensive checks. The structures expose raw arrays and copied parameter blocks, so there is no runtime validation layer between firmware data and PID math.

## Test/Build Signals
Build signals are successful compilation of `windfarm_pid.c` and every policy module that includes this header. Static checks should verify imported firmware history sizes never exceed the max constants before calling the PID initializer.
