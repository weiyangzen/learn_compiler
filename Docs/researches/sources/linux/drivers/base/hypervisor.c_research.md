# Research: sources/linux/drivers/base/hypervisor.c

## Purpose
`hypervisor.c` creates the root `/sys/hypervisor` kobject for hypervisor-related kernel subsystems.

## Important APIs/Data Structures
The file exports `struct kobject *hypervisor_kobj` and defines `hypervisor_init()` as the initializer.

## Control Flow
`hypervisor_init()` creates a top-level kobject named `hypervisor`, stores the global pointer, and returns `-ENOMEM` if allocation fails.

## Dependencies
It relies on generic kobject support and driver-core initialization sequencing from `base.h`.

## Integration Points
`driver_init()` invokes this early so virtualization or hypervisor-specific code can later attach sysfs children beneath `/sys/hypervisor`.

## Risks
Like `firmware.c`, this file assumes the created kobject lives for the remainder of system lifetime and offers no local teardown path. Failure removes a common anchor that later code may expect.

## Test/Build Signals
The observable signal is presence of `/sys/hypervisor`. Any initialization failure would surface as a missing sysfs root or a propagated `-ENOMEM` during driver-model bringup.
