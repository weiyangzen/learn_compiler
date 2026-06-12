# Research: sources/linux/arch/sh/boards/mach-migor/Kconfig

## Purpose
This Kconfig file exposes board selection knobs for `mach-migor` and ties them into the SH architecture menu. It defines the configuration surface for symbols such as `SH_MIGOR_QVGA`, `SH_MIGOR_RTA_WVGA`, which in turn decide which board objects and optional features become reachable at build time.

## Important APIs/data structures
The primary interfaces are configuration symbols `SH_MIGOR_QVGA`, `SH_MIGOR_RTA_WVGA`. Those symbols are consumed by board Makefiles and higher-level SH menu logic to gate inclusion of optional hardware paths. Supporting constraints include `default SH_MIGOR_QVGA`.

## Control flow
There is no executable control flow here. During configuration, menu logic presents the symbols, applies dependency expressions, and emits the resulting `CONFIG_*` values that downstream Makefiles consume.

## Dependencies
This file depends on the Kconfig parser plus architecture symbols referenced in constraints such as `default SH_MIGOR_QVGA`. Its outputs are consumed immediately by the neighboring board Makefile and by menu visibility logic.

## Integration points
Its integration point is the SH board configuration menu. The symbols defined here directly feed neighboring Makefiles and decide whether optional board files like IRQ helpers, LCD tables, or push-switch support are present in the kernel.

## Risks
The main risk is configuration drift. Incorrect dependencies or defaults can make a board unselectable, expose incompatible options, or cause later link errors when Makefile logic no longer matches the symbol contract.

## Test/build signals
Validation comes from `make menuconfig`/`make oldconfig` accepting the symbols, from the expected board options appearing in the SH menu, and from downstream builds using the selected symbols without unresolved objects.
