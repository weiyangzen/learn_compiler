# Research: sources/linux/drivers/rapidio/Makefile

## Purpose
This Makefile describes how the RapidIO subsystem is built. It creates the core `rapidio.o` composite object, adds optional enumeration and channelized messaging objects, recurses into switch and device subdirectories when RapidIO is enabled, and turns on subtree debug compilation when requested.

## Important APIs and Data Structures
- `obj-$(CONFIG_RAPIDIO) += rapidio.o` builds the core RapidIO object as built-in or module according to the main Kconfig symbol.
- `rapidio-y := rio.o rio-access.o rio-driver.o rio-sysfs.o` defines the core object members.
- `obj-$(CONFIG_RAPIDIO_ENUM_BASIC) += rio-scan.o` builds basic discovery/enumeration support.
- `obj-$(CONFIG_RAPIDIO_CHMAN) += rio_cm.o` builds channelized messaging.
- `obj-$(CONFIG_RAPIDIO) += switches/ devices/` recurses into RapidIO switch and controller/device support.
- `subdir-ccflags-$(CONFIG_RAPIDIO_DEBUG) := -DDEBUG` enables debug sections across the subtree.

## Control Flow
Kbuild evaluates the top-level `CONFIG_RAPIDIO` symbol first. When enabled, it builds the composite core and descends into child directories. Optional objects are added independently based on their own tristate symbols. If debug is enabled, the compiler flag is propagated to subdirectories so debug macros in files such as `rio_mport_cdev.c` and `tsi721.h` become active.

## Dependencies
This file depends on the Kconfig symbols declared in `drivers/rapidio/Kconfig` and the existence of core source files `rio.c`, `rio-access.c`, `rio-driver.c`, and `rio-sysfs.c`. It also assumes `switches/` and `devices/` contain their own Makefiles.

## Integration Points
`rio-access.c` and `rio-driver.c` from this work item are core members of `rapidio.o`. Device support such as `rio_mport_cdev.o` and `tsi721_mport.o` is included through the `devices/` subdirectory. The debug flag controls whether `DBG_*` module parameters and debug print gates compile into listed RapidIO device files.

## Risks
- `subdir-ccflags` applies broadly to child directories, so enabling debug may increase log volume in multiple drivers at once.
- The composite core always includes access, driver, sysfs, and base files together; partial core builds are not represented.
- A mismatch between Kconfig symbols and object names in child Makefiles would only surface at build time.

## Test and Build Signals
Kbuild checks include `CONFIG_RAPIDIO=y` built-in linkage, `CONFIG_RAPIDIO=m` module creation, and optional object inclusion for enumeration and channelized messaging. A debug build should show `-DDEBUG` on RapidIO compile commands. Dependency tests should confirm that disabling `RAPIDIO` prevents recursion into `switches/` and `devices/`.
