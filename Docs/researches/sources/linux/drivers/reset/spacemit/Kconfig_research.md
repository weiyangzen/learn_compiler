# Research: sources/linux/drivers/reset/spacemit/Kconfig

## Purpose
Defines reset-controller configuration options for SpacemiT platforms and their shared common implementation.

## Important APIs/Data Structures
The key symbols are `RESET_SPACEMIT_COMMON`, `RESET_SPACEMIT_K1`, and `RESET_SPACEMIT_K3`. The common symbol is tristate and selects `AUXILIARY_BUS`; K1 and K3 select the common implementation.

## Control Flow
The menu is visible for `ARCH_SPACEMIT` or `COMPILE_TEST`. K1 depends on `SPACEMIT_K1_CCU` and defaults to that CCU symbol. K3 similarly depends on and defaults to `SPACEMIT_K3_CCU`.

## Dependencies
Depends on SpacemiT CCU drivers for SoC-specific reset providers and the auxiliary bus for child-device binding.

## Integration Points
These symbols control compilation of the SpacemiT reset Makefile entries and tie reset support to the clock-controller units that instantiate auxiliary reset devices.

## Risks
If a CCU symbol is disabled, the matching reset driver cannot be enabled. The hidden common symbol is only selected by SoC-specific drivers, so direct user selection is not intended.

## Test/Build Signals
Build signals are Kconfig resolution for K1/K3 CCU configurations and successful selection of `RESET_SPACEMIT_COMMON` and `AUXILIARY_BUS`.
