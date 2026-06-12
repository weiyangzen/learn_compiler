# Research: sources/linux/arch/um/drivers/Makefile

## Purpose
Driver object map for UML. It groups mixed kernel/user objects into logical driver modules and connects them to Kconfig symbols.

## Important APIs/data structures
Important object bundles are `vector-objs`, `mconsole-objs`, `ubd-objs`, `port-objs`, `rtc-objs`, and the `harddog-builtin-*` split. `USER_OBJS` and per-object `CFLAGS_*` lines also matter because they control host-side compilation of channel helpers.

## Control flow
kbuild expands the `*-objs` aggregates, conditionally appends top-level objects with `obj-$(CONFIG_...)`, then imports `arch/um/scripts/Makefile.rules` to apply the UML mixed-object build rules.

## Dependencies
Depends on Kconfig symbols from `arch/um/Kconfig` and `drivers/Kconfig`, plus the UML build rules included at the end of the file.

## Integration points
This file is the concrete bridge from config symbols to translation units. It is what makes `mconsole_kern.c` and `mconsole_user.c` link together as a single logical driver, likewise for `ubd` and `vector`.

## Risks
The main risk is build graph skew: forgetting a host-side helper in `USER_OBJS` or moving an object between aggregate lists can produce link-time failures that are specific to UML.

## Test/build signals
Expected signals are correct archive/object composition during build and successful linking of mixed user/kernel UML drivers.
