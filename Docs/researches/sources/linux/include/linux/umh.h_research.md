# Research: sources/linux/include/linux/umh.h

## Purpose
This header declares the usermode-helper API for launching userspace programs from kernel context and coordinating helper availability during freezer/disable states.

## Important APIs/Data Structures
`struct subprocess_info` carries work item state, completion, path, argv/envp, wait mode, return value, optional credential initializer, cleanup callback, and private data. APIs include `call_usermodehelper`, setup/exec split helpers, disable/enable helpers, and read-side lock helpers. Wait flags include `UMH_NO_WAIT`, `UMH_WAIT_EXEC`, `UMH_WAIT_PROC`, `UMH_KILLABLE`, and `UMH_FREEZABLE`.

## Control Flow
Callers either invoke the one-shot helper or allocate `subprocess_info`, customize credentials/data, and execute. Disable depth gates helper execution during freezing or global disable.

## Dependencies
It depends on GFP allocation, errno, compiler attributes, workqueues, sysctl, credentials, files, completions, and work structs.

## Integration Points
Firmware loading, hotplug, module helpers, and subsystem policy hooks use this interface to cross from kernel to userspace.

## Risks
Launching userspace from kernel context has security, lifetime, and deadlock risks. Wait mode and freezer interactions must match caller context.

## Test/Build Signals
Signals include helper execution return codes, freezer tests, disable-depth behavior, and builds of subsystems invoking usermode helpers.
