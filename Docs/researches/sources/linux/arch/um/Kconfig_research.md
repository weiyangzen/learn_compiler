# Research: sources/linux/arch/um/Kconfig

## Purpose
Top-level UML architecture configuration menu. It defines the core architecture identity, memory model, linking mode, hostfs and mconsole availability, SMP limits, and time-travel options before delegating into UML driver Kconfig menus.

## Important APIs/data structures
Primary symbols are `UML`, `SMP`, `STATIC_LINK`, `HOSTFS`, `MCONSOLE`, `UML_TIME_TRAVEL_SUPPORT`, and `UML_MAX_USERSPACE_ITERATIONS`. The file also sources `arch/$(HEADER_ARCH)/um/Kconfig` for host-subarch details and `arch/um/drivers/Kconfig` for driver toggles.

## Control flow
Kconfig evaluation starts in the UML menu, derives architecture capability symbols through `select` clauses, exposes user-facing prompts such as `SMP` and `STATIC_LINK`, then conditionally opens the nested driver and power-management menus. Several later build decisions in `arch/um/Makefile` and driver makefiles key directly off these booleans.

## Dependencies
Depends on Kconfig core semantics plus host-architecture Kconfig fragments and the UML drivers Kconfig subtree. Runtime implications mentioned here map to code in `mconsole_kern.c`, `stdio_console.c`, `ssl.c`, `rtc_kern.c`, and `chan_kern.c`.

## Integration points
This file is the integration point between generic kernel Kconfig and UML-specific code. Symbols like `CONFIG_MCONSOLE`, `CONFIG_SSL`, `CONFIG_UML_RTC`, and `CONFIG_UML_NET_VECTOR` determine which translation units from the listed driver makefiles are built.

## Risks
Many symbols cascade through `select`, so a small change can widen build scope or silently change runtime behavior. `STATIC_LINK` and `UML_TIME_TRAVEL_SUPPORT` are especially sensitive because they alter host-library assumptions and I/O timing semantics used by channel and RTC code.

## Test/build signals
Signals are mostly configuration-time and build-time: visible menu entries, dependency pruning, and compilation of the corresponding driver objects. Regressions usually appear as missing config prompts, wrong default binaries, or build failures in conditionally selected UML drivers.
