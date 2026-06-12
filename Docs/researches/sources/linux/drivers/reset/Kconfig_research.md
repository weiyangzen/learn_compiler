# Research: sources/linux/drivers/reset/Kconfig

## Purpose
This Kconfig file defines the reset-controller subsystem menu and the build-time configuration switches for reset controller drivers. It gates the generic framework behind `RESET_CONTROLLER` and exposes SoC, firmware, GPIO, and auxiliary-bus reset provider options.

## Important APIs/data structures
The important configuration symbols include `ARCH_HAS_RESET_CONTROLLER`, `RESET_CONTROLLER`, and driver symbols such as `RESET_A10SR`, `RESET_ASPEED`, `RESET_GPIO`, `RESET_IMX7`, `RESET_K230`, `RESET_NPCM`, and `RESET_QCOM_AOSS`. Several options select dependencies such as `AUXILIARY_BUS`, `REGMAP_MMIO`, `MFD_SYSCON`, `RESET_SIMPLE`, or `GPIOLIB`.

## Control flow
Kconfig flow starts with the top-level `RESET_CONTROLLER` menu. Driver options are evaluated only inside `if RESET_CONTROLLER`. The file then sources vendor submenus for Amlogic, Hisilicon, Spacemit, StarFive, STi, and Tegra near the end.

## Dependencies
Dependencies are architecture and subsystem oriented: examples include `ARCH_ASPEED`, `ARCH_MESON`, `ARCH_QCOM`, `ARCH_MXC`, `MFD_SYSCON`, `TI_SCI_PROTOCOL`, and `COMPILE_TEST`. These dependencies determine when drivers are visible or buildable.

## Integration points
The symbols map directly to object selections in `drivers/reset/Makefile` and subdirectory Makefiles. They also express subsystem coupling by selecting common library code or buses needed by the selected reset providers.

## Risks
Incorrect dependency expressions can hide a driver on supported hardware or allow builds without required infrastructure. Defaults tied to architecture symbols can unexpectedly include reset drivers in allyesconfig or platform builds.

## Test/build signals
Build coverage is driven by Kconfig selection. `COMPILE_TEST` clauses provide broader build-test reach, while default architecture selections indicate intended platform build integration.
