# Research: sources/linux/sound/soc/sof/pm.c

## Purpose
Implements generic SOF firmware boot orchestration and runtime/system power-management transitions.

## Important APIs/Data Structures
Exports `snd_sof_boot_dsp_firmware()`, runtime PM callbacks, system suspend/resume callbacks, prepare/complete callbacks, and `snd_sof_dsp_power_down_notify()`. Uses firmware state, DSP power state, system suspend target, IPC PM ops, topology setup/teardown ops, and module parameter `on_demand_boot`.

## Control Flow
Boot serializes on `dsp_fw_boot_mutex`, loads firmware, runs it, resumes tracing, restores pipelines, resumes unmanaged clients, and optionally sends context restore. Resume powers hardware, handles DSPless and D0 low-power cases, optionally defers boot for on-demand mode, or boots firmware. Suspend tears down pipelines when active, prepares streams for resume, suspends trace and clients, optionally sends context save, calls platform suspend, and resets firmware state unless staying in D0.

## Dependencies
Depends on platform PM ops through `ops.h`, SOF loader, topology IPC ops, trace helpers, client suspend/resume, ACPI target-state discovery, and debugfs caching when enabled.

## Integration Points
ACPI and OF device glue export these callbacks in their PM ops. Platform shutdown paths may call `snd_sof_suspend()`.

## Risks
Wrong target-state selection can power down active D0i3-compatible streams. Context-save failures are treated differently for runtime PM versus system PM. This snapshot contains a duplicated suspend-callback conditional in visible source; verify compiled source quality.

## Test/Build Signals
Validate runtime suspend/resume, S0ix/S3/S4/S5 prepare targets, on-demand boot, trace resume/suspend, topology restore/teardown, client notifications, and firmware crash/boot-failed recovery.
