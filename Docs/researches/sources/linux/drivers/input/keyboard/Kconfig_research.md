# Research: sources/linux/drivers/input/keyboard/Kconfig

## Purpose
This file defines the Kconfig menu for keyboard input drivers. It gates keyboard-driver visibility behind `INPUT_KEYBOARD` and declares build-time options, dependencies, selected helper libraries, help text, and module names for many keyboard drivers.

## Important APIs and Data Structures
- `menuconfig INPUT_KEYBOARD` enables the keyboard-driver menu and defaults to `y`.
- `config KEYBOARD_ADC`, `KEYBOARD_ADP5520`, `KEYBOARD_ADP5585`, `KEYBOARD_ADP5588`, and `KEYBOARD_AMIGA` correspond to listed source files in this work item.
- Dependency expressions such as `depends on IIO`, `depends on PMIC_ADP5520`, `depends on MFD_ADP5585`, `depends on I2C`, and `depends on AMIGA` control when drivers can be selected.
- `select INPUT_MATRIXKMAP`, `select GPIOLIB`, and `select GPIOLIB_IRQCHIP` pull in support required by matrix/GPIO-capable keypad drivers.

## Control Flow
Kconfig processing presents `INPUT_KEYBOARD`; if enabled, each `config KEYBOARD_*` entry becomes available subject to dependencies. Selected tristate symbols later drive object inclusion in the keyboard `Makefile`. Help text documents expected hardware and module names but does not execute at runtime.

## Dependencies
This file depends on Kconfig language semantics and symbols defined elsewhere in the kernel tree, including architecture symbols, subsystem symbols, and helper-library symbols. For the listed drivers, the key dependencies are IIO, PMIC/MFD support, I2C, GPIOLIB, matrix keymap support, and AMIGA platform support.

## Integration Points
Its primary integration point is `sources/linux/drivers/input/keyboard/Makefile`, which maps selected `CONFIG_KEYBOARD_*` symbols to object files. It also integrates with platform firmware expectations by documenting board-specific or firmware-provided configuration for drivers such as ADC ladder buttons and matrix keypads.

## Risks
Incorrect dependencies can expose drivers without required subsystems or hide valid build combinations. Missing `select` statements can cause compile failures when source files use helper APIs. Help text and module names can drift from actual object names. Because this file covers many drivers, unrelated edits can unintentionally affect menu visibility or allmodconfig coverage.

## Test and Build Signals
Signals include `oldconfig/menuconfig` visibility checks, `allyesconfig` or targeted builds for selected symbols, and verifying that selected symbols produce the expected objects in the Makefile. For the listed entries, build matrix checks should cover enabled, module, and dependency-disabled states.
