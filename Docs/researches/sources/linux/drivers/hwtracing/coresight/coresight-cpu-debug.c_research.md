# Research: sources/linux/drivers/hwtracing/coresight/coresight-cpu-debug.c

## Purpose
This file implements the CoreSight CPU external debug module driver. It samples CPU debug registers, especially EDPCSR, and dumps per-CPU program-counter context during kernel panic when enabled.

## Important APIs and Data Structures
- `struct debug_drvdata` stores clock, MMIO base, CPU number, register presence flags, sampled register values, and device pointer.
- Per-CPU `debug_drvdata` maps debug modules to CPUs.
- `debug_enable` is a module parameter and debugfs-controlled knob.
- Register helpers cover OS unlock, power-up request, access permission checks, register reads, PC adjustment, and formatted emergency dumps.
- AMBA and platform drivers share `__debug_probe()` and `__debug_remove()`.

## Control Flow
Probe enables clocks, resolves the associated CPU, maps registers, stores per-CPU driver data, calls `debug_init_arch_data()` on the target CPU to detect EDPCSR/EDCIDSR/EDVIDSR support, initializes debugfs and a panic notifier on first device, and drops runtime PM if disabled. The panic notifier try-locks `debug_lock`, skips if disabled, then iterates possible CPUs, powers up debug access, samples registers, and logs adjusted PC and optional context IDs/state. Users can toggle `debug_enable` through debugfs, causing PM runtime gets or puts across all probed CPU debug devices.

## Dependencies
The driver depends on AMBA/platform buses, CoreSight lock macros, CPU topology helpers, SMP calls, PM runtime, debugfs, panic notifier, clocks, ACPI/AMBA IDs, and architecture CP/debug register semantics.

## Integration Points
It registers through `coresight_init_driver()` and is therefore paired with CoreSight core driver registration conventions, but it is not a normal CoreSight trace path component. It integrates with panic reporting rather than path enable/disable. Debugfs exposes `/sys/kernel/debug/coresight_cpu_debug/enable`.

## Risks
External debug register access can lock up if the CPU power domain is off or OS double lock is held, so access permission logic is central. Panic-time code must avoid blocking; it uses `mutex_trylock()` and emergency logging. EDPCSR value adjustment differs for 32-bit ARM/Thumb and 64-bit modes. Runtime PM reference balance spans multiple CPUs and failure rollback paths.

## Test and Build Signals
Build signals are AMBA/platform driver compilation with CoreSight CPU debug config. Runtime validation includes probe logs per CPU, debugfs enable toggling, PM runtime state changes, and controlled panic or notifier testing showing EDPRSR and EDPCSR output when supported.
