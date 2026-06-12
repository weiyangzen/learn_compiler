# Research: sources/linux/arch/powerpc/sysdev/fsl_mpic_timer_wakeup.c

## Purpose
Implements a small sysfs-driven wakeup timer service on top of Freescale MPIC global timers.

## Important APIs/Data Structures
`struct fsl_mpic_timer_wakeup` stores the current `mpic_timer` and a `work_struct` for deferred cleanup. Global state is `fsl_wakeup` plus `sysfs_lock`. The sysfs attribute is `timer_wakeup`.

## Control Flow
`fsl_wakeup_sys_init()` allocates the global object, initializes cleanup work, gets the MPIC bus root device, and creates the `timer_wakeup` sysfs file. Reading the file returns remaining time if a timer is active. Writing parses a requested interval, frees any existing timer, and either exits for zero or requests a new MPIC timer, enables its IRQ as a wake source, and starts it. When the timer IRQ fires, `fsl_mpic_timer_irq()` schedules deferred cleanup; `fsl_free_resource()` disables wake and frees the timer under the mutex. Module exit removes the sysfs file and frees any active timer.

## Dependencies
Depends on MPIC timer APIs (`mpic_request_timer`, `mpic_start_timer`, `mpic_get_remain_time`, `mpic_free_timer`), the MPIC bus subsystem root, sysfs/device-core APIs, and workqueues.

## Integration Points
Exposes a simple user-space interface on the MPIC bus root device for scheduling a wakeup timer without binding to a specific functional driver.

## Risks
The design is global and single-shot: only one timer can exist. Cleanup is deferred from IRQ context, so races between sysfs writes and scheduled free work are controlled by the mutex and need to stay that way. Invalid timer allocation returns `-EINVAL`, which may hide finer-grained MPIC reasons.

## Test/Build Signals
Built under `CONFIG_FSL_MPIC_TIMER_WAKEUP`. Runtime validation includes presence of the `timer_wakeup` sysfs attribute, a decrementing readback value, and wake-enabled timer interrupts that self-clean correctly.
