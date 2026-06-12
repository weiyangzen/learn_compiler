# Research: sources/linux/drivers/sh/Kconfig

## Purpose
Defines the top-level Kconfig menu for SuperH / SH-Mobile driver options and includes interrupt-controller configuration.

## Important APIs/Data Structures
This is declarative Kconfig. It creates the menu `SuperH / SH-Mobile Driver Options` and sources `drivers/sh/intc/Kconfig`.

## Control Flow
There is no runtime control flow. During configuration, entering this menu exposes the INTC options defined in the sourced file, then closes the menu.

## Dependencies
Depends on Kconfig processing and the existence of `drivers/sh/intc/Kconfig`. Actual symbols are declared in the included file rather than here.

## Integration Points
This file is reached from the kernel's driver configuration hierarchy and acts as the parent for SH-specific driver options. Its main integration point is the INTC configuration subtree.

## Risks
Because this file only sources INTC, any new SH driver Kconfig option must be added here or through another sourced file to become user-visible. A wrong source path would hide all SH interrupt-controller options.

## Test/Build Signals
Configuration tests should confirm the menu appears and that `SH_INTC`, `INTC_USERIMASK`, `INTC_BALANCING`, and `INTC_MAPPING_DEBUG` are reachable when their dependencies are met.
