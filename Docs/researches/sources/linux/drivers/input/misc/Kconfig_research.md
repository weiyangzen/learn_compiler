# Research: sources/linux/drivers/input/misc/Kconfig

## Purpose

This file defines Kconfig options for miscellaneous input drivers. In this work item, the relevant entries gate PMIC onkey drivers and AD714x capacitive-touch bus support.

## Important APIs/Data Structures

- `menuconfig INPUT_MISC` creates the parent menu and controls visibility of all miscellaneous input options.
- `config INPUT_88PM860X_ONKEY`, `INPUT_88PM80X_ONKEY`, `INPUT_88PM886_ONKEY`, and `INPUT_AB8500_PONKEY` define PMIC power-key driver options and parent MFD dependencies.
- `config INPUT_AD714X` defines the shared AD714x core option.
- `config INPUT_AD714X_I2C` and `INPUT_AD714X_SPI` select bus glue options, depend on the core plus I2C or SPI, and default to `y` when dependencies are met.

## Control Flow

Kconfig evaluation first exposes `INPUT_MISC`; when enabled, the individual tristate options become visible. Selecting a PMIC onkey option requires its corresponding MFD symbol. Selecting AD714x support enables the core option, then the I2C/SPI transport options can be enabled based on bus availability.

## Dependencies

The relevant dependencies are `MFD_88PM860X`, `MFD_88PM800`, `MFD_88PM886_PMIC`, `AB8500_CORE`, `I2C`, and `SPI`. The file also defines many unrelated miscellaneous input options in the same menu.

## Integration Points

These symbols drive object inclusion in `drivers/input/misc/Makefile` and determine whether the corresponding platform, I2C, or SPI drivers are built in, modular, or omitted.

## Risks

Dependency mistakes can expose drivers without required parent MFD or bus infrastructure. The AD714x bus options default to enabled when the core and bus are present, which can surprise minimal configurations. Help text and module names are part of user-facing configuration documentation.

## Test/Build Signals

Signals include `menuconfig` visibility under `INPUT_MISC`, correct dependency pruning, generated `.config` symbols, and matching object selection in the Makefile for built-in or module builds.
