# Research: sources/linux/drivers/platform/olpc/olpc-ec.c

## Purpose
This file implements the generic OLPC embedded-controller core. It serializes EC commands, exposes helper APIs to other kernel code, registers a DCON regulator controlled by EC commands, supports optional debugfs command injection, and coordinates EC behavior across suspend/resume.

## Important APIs/Data Structures
- `struct olpc_ec_driver` is supplied by platform-specific EC transports through `olpc_ec_driver_register()`.
- `struct olpc_ec_priv` holds the current transport, work item, command queue, command mutex, DCON state, debugfs directory, wake mask, and suspend guard.
- `struct ec_cmd_desc` represents one queued command and completion.
- Exported APIs include `olpc_ec_cmd()`, `olpc_ec_wakeup_set()`, `olpc_ec_wakeup_clear()`, `olpc_ec_mask_write()`, `olpc_ec_wakeup_available()`, and `olpc_ec_sci_query()`.
- `dcon_regulator_ops` exposes EC-controlled DCON power as a regulator named `dcon`.

## Control Flow
The platform driver named `olpc-ec` probes only after a transport has registered. Probe allocates state, initializes the command worker and queue, stores global `ec_priv`, reads EC firmware revision, registers the DCON regulator, and creates debugfs if enabled. Callers submit commands through `olpc_ec_cmd()`, which builds a stack descriptor, queues it under a spinlock, schedules the worker, and waits for completion. The worker dequeues one command, serializes hardware access with `cmd_lock`, calls the transport `ec_cmd` callback, completes the waiter, and reschedules itself for remaining queued work. Suspend writes the configured wake mask and delegates to transport suspend before marking the core suspended; resume clears the flag and calls transport resume.

## Dependencies
The core depends on completions, workqueues, spinlocks, mutexes, lists, platform devices, regulator framework, optional debugfs, and `linux/olpc-ec.h` command definitions. It depends on a transport driver to register before the `olpc-ec` platform device probes.

## Integration Points
Platform transports such as `olpc-xo175-ec.c` register callbacks and create the `olpc-ec` platform device. Other OLPC drivers use the exported EC command and SCI mask helpers. The regulator framework exposes DCON power control, and debugfs exposes `olpc-ec/cmd` for privileged raw EC commands.

## Risks
The design uses global singleton pointers, so multiple EC instances are not supported. Command descriptors are stack allocated and rely on synchronous completion before returning. Commands during suspend are rejected because EC protocol state can desynchronize across sleep. The debugfs command parser deliberately allows arbitrary EC commands and must remain restricted.

## Test/Build Signals
Build requires `CONFIG_OLPC_EC` and regulator support. Runtime signals include successful firmware revision read, `dcon` regulator registration, functional exported EC commands, debugfs command responses when `CONFIG_DEBUG_FS` is enabled, and suspend/resume wake mask behavior.
