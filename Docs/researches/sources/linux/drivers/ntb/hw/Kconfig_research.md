# Research: sources/linux/drivers/ntb/hw/Kconfig

## Purpose
This Kconfig aggregator includes the hardware-specific NTB driver menus.

## Important APIs/Data Structures
There are no C APIs. The important configuration integration is the sequence of `source` directives for AMD, IDT, Intel, EPF, and Switchtec/MSCC NTB hardware drivers.

## Control Flow
When sourced by the top-level NTB Kconfig, this file exposes each hardware driver's own Kconfig symbols by including its subdirectory Kconfig file.

## Dependencies
Dependencies are declared in the sourced files. This file itself assumes it is included inside the `if NTB` block from the parent Kconfig.

## Integration Points
It connects `drivers/ntb/Kconfig` to `drivers/ntb/hw/*/Kconfig` so hardware symbols can drive `drivers/ntb/hw/Makefile`.

## Risks
Any missing or renamed sourced Kconfig path breaks menu parsing. Ordering can affect menu presentation but does not add dependencies by itself.

## Test/Build Signals
Configuration parsing with `CONFIG_NTB=y/m` should show AMD, IDT, Intel, EPF, and Switchtec hardware options without Kconfig source errors.
