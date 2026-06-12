# Research: sources/linux/drivers/counter/Makefile

## Purpose
This Makefile fragment defines how the Generic Counter core and individual counter drivers are linked. For the listed subset, it shows that the counter core is a composite object and that `104-quad-8.o` is built when its Kconfig symbol is enabled.

## Important APIs/data structures
- `obj-$(CONFIG_COUNTER) += counter.o` emits the subsystem core object.
- `counter-y := counter-core.o counter-sysfs.o counter-chrdev.o` defines the core’s linked members.
- `obj-$(CONFIG_104_QUAD_8) += 104-quad-8.o` conditionally builds the ACCES ISA driver.
- The rest of the object lines map other counter/capture Kconfig symbols to their implementation files.

## Control flow
During kernel build, kbuild evaluates enabled `CONFIG_*` symbols and links `counter.o` when the subsystem is enabled. It then emits individual driver objects, including `104-quad-8.o`, for each selected implementation.

## Dependencies
- Depends on symbols declared in `drivers/counter/Kconfig`.
- Depends on the presence of core files `counter-core.c`, `counter-sysfs.c`, `counter-chrdev.c`, and the individual driver sources.

## Integration points
- Provides the build-time bridge from the counter Kconfig menu to the actual subsystem and driver objects.
- Encodes that the counter core is shared by all listed drivers rather than duplicated per driver.

## Risks
- Any future split/rename of the counter core must keep `counter-y` synchronized or the subsystem will fail to link.
- Driver symbol mismatches between Kconfig and Makefile would surface only at build-selection time.

## Test/build signals
- Build signal: `CONFIG_COUNTER` governs whether the subsystem core exists; `CONFIG_104_QUAD_8` governs whether the ISA driver object is built.
- Link signal: successful `counter.o` creation requires all three core members to resolve cleanly.
