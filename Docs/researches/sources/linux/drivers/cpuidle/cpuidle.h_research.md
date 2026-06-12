# Research: sources/linux/drivers/cpuidle/cpuidle.h

## Purpose
Defines the internal cpuidle subsystem interface shared by the core, drivers, governors, and sysfs code in this directory.

## Important APIs/Data Structures
- Declares global state such as `param_governor`, `cpuidle_curr_governor`, `cpuidle_prev_governor`, `cpuidle_governors`, `cpuidle_detected_devices`, `cpuidle_lock`, and `cpuidle_driver_lock`.
- Declares internal helpers for idle-loop installation, governor switching, sysfs setup, and state entry.
- Provides coupled-idle prototypes when `CONFIG_ARCH_NEEDS_CPU_IDLE_COUPLED` is enabled and no-op inline stubs otherwise.

## Control Flow
There is no runtime logic here; the header gates compilation and chooses between real coupled-idle APIs and stubbed fallbacks. That lets the core call coupled-idle hooks unconditionally while keeping non-coupled architectures lightweight.

## Dependencies
Depends on public `linux/cpuidle.h` types and the architecture configuration option `CONFIG_ARCH_NEEDS_CPU_IDLE_COUPLED`.

## Integration Points
Included by the cpuidle core, driver registration code, governor code, and sysfs implementation. It is the private contract for symbols that are not part of the public cpuidle driver header.

## Risks
Because this header centralizes internal globals, signature drift here can break multiple compilation units at once. The stubbed coupled-idle behavior returns sentinel values like `-1`, so callers must preserve the current assumptions about non-coupled builds.

## Test/Build Signals
Main build signal is compile-time: successful builds across coupled and non-coupled configurations confirm the prototypes and stubs match all call sites.
