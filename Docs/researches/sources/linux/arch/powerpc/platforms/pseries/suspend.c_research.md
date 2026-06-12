# Research: sources/linux/arch/powerpc/platforms/pseries/suspend.c

## Purpose
This file implements pseries partition hibernation/suspend-to-memory initiation through a sysfs `hibernate` control and the platform suspend ops. It coordinates with hypervisor VASI state and resumes with post-mobility fixups.

## Important APIs/Data Structures
- `pseries_suspend_begin()`: checks `H_VASI_STATE` for a supplied stream ID and waits until the partition is in the expected suspending state.
- `pseries_suspend_enter()`: final suspend hook that calls `rtas_ibm_suspend_me()`.
- `dev_attr_hibernate`: sysfs control used to trigger hibernation.
- `pseries_suspend_ops`: platform suspend operations installed with `suspend_set_ops()`.

## Control Flow
`pseries_suspend_init()` runs as a pseries device initcall, skips non-LPAR systems, registers the `power` subsystem/sysfs file, and installs suspend ops. Writing a hex stream ID to the `hibernate` file requires `CAP_SYS_ADMIN`, polls `pseries_suspend_begin()` until the hypervisor stops returning `-EAGAIN`, and then calls `pm_suspend(PM_SUSPEND_MEM)`. On success it returns the write count and runs `post_mobility_fixup()`.

## Dependencies
It depends on hypervisor VASI and RTAS suspend services, the PM core, sysfs subsystem registration, and pseries mobility-fixup support from the DLPAR/mobility code.

## Integration Points
The direct user-space integration point is `/sys/devices/system/power/hibernate` under the registered bus root. The kernel-side integration point is `suspend_set_ops()`, which makes the generic PM core call `pseries_suspend_enter()`.

## Risks
The interface assumes user space obtains a valid stream ID from the HMC and writes it correctly in hex. Suspend readiness is polled with one-second sleeps and no explicit upper bound beyond the VASI-state transition eventually completing. Resume correctness depends on `post_mobility_fixup()` covering any topology or device-tree changes caused by migration/hibernation.

## Test/Build Signals
The pseries device initcall, visible `hibernate` sysfs file, and installed suspend ops are the main signals. There are no local tests; validation requires a PowerVM LPAR with supported suspend/hibernate firmware behavior and a management path that supplies stream IDs.
