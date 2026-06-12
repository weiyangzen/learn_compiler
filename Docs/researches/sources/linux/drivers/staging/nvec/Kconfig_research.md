# Research: sources/linux/drivers/staging/nvec/Kconfig

## Purpose
Defines build options for the NVIDIA Embedded Controller staging drivers and their child functions.

## Important APIs/Data Structures
Options are `MFD_NVEC`, `KEYBOARD_NVEC`, `SERIO_NVEC_PS2`, `NVEC_POWER`, and `NVEC_PAZ00`. The root MFD option selects `MFD_CORE` and depends on `I2C`, `GPIOLIB`, and `ARCH_TEGRA`; child options depend on `MFD_NVEC` plus their subsystem.

## Control Flow
Kconfig gates the EC transport and optional keyboard, PS/2 mouse, power-supply, and PAZ00 LED modules. Each option can be built in, modular, or disabled.

## Dependencies
Depends on Tegra platform support, GPIO, I2C, input, serio, power-supply, LED class, and MFD core.

## Integration Points
Feeds the NVEC Makefile and determines which MFD child platform drivers can bind to cells created by `nvec.c`.

## Risks
The root option is restricted to `ARCH_TEGRA`, so compile-test coverage is limited. Child modules are useless without a probed parent EC.

## Test/Build Signals
Expected module names from help are `mfd-nvec`, `keyboard-nvec`, `serio-nvec-ps2`, `nvec-power`, and `nvec-paz00`; enabled configs should compile corresponding objects in the NVEC Makefile.
