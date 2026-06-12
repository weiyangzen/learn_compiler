# Research: sources/linux/drivers/staging/Kconfig

## Purpose
Defines the top-level `STAGING` menu and includes Kconfig files for all staging drivers in this source subset, including fbtft and axis-fifo.

## Important APIs/Data Structures
`menuconfig STAGING` is a boolean gate. The `if STAGING` block uses `source` directives for staging subdirectories.

## Control Flow
When `STAGING` is enabled, Kconfig evaluates each sourced driver menu. When disabled, all sourced staging driver options are hidden.

## Dependencies
Depends on the Kconfig language and the existence of each referenced `drivers/staging/*/Kconfig` file.

## Integration Points
Feeds kernel configuration for `drivers/staging/Makefile`; fbtft and axis-fifo only become selectable through this top-level gate.

## Risks
Missing or renamed sourced Kconfig files break configuration. The help text explicitly warns that staging interfaces may change and enabling staging can taint support expectations.

## Test/Build Signals
Run a kernel configuration target with `STAGING=y` and verify fbtft/axis-fifo menus appear.
