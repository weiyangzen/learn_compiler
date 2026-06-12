# Research: sources/linux/drivers/pinctrl/sunxi/Kconfig

## Purpose
This Kconfig file controls which Allwinner/Sunxi pin controller drivers are available in kernel builds. It defines the common `PINCTRL_SUNXI` helper and per-SoC symbols for main PIO and R-PIO controllers across older ARM, ARM64, and RISC-V Allwinner families.

## Important APIs/Data Structures
`PINCTRL_SUNXI` is a hidden boolean selected by each concrete driver symbol. It selects core kernel facilities needed by all Sunxi pinctrl drivers: `PINMUX`, `GENERIC_PINCONF`, and `GPIOLIB`. Per-SoC symbols such as `PINCTRL_SUN4I_A10`, `PINCTRL_SUN20I_D1`, `PINCTRL_SUN50I_A64`, `PINCTRL_SUN50I_H616_R`, and `PINCTRL_SUN55I_A523_R` provide prompts, defaults, and `select PINCTRL_SUNXI`.

## Control Flow
Kconfig evaluation is gated by `if ARCH_SUNXI`. When an architecture or machine option matches a `default` expression, the corresponding pinctrl symbol becomes enabled by default. Selecting any SoC symbol selects `PINCTRL_SUNXI`, which in turn enables shared pinmux, pinconf, and GPIO infrastructure for compilation.

## Dependencies
The file depends on machine and architecture symbols such as `ARCH_SUNXI`, `MACH_SUNIV`, `MACH_SUN4I`, `MACH_SUN7I`, `MACH_SUN8I`, `MACH_SUN9I`, `ARM64`, and `RISCV`. It also depends on core pinctrl and GPIO Kconfig symbols selected by `PINCTRL_SUNXI`.

## Integration Points
The symbols defined here are consumed directly by `sources/linux/drivers/pinctrl/sunxi/Makefile`, which maps each enabled symbol to a specific object file. They also influence whether device-tree compatible strings for a platform have a matching built-in or modular driver available.

## Risks
Incorrect defaults can omit the pin controller for a boot platform, causing broad device-tree pinmux and GPIO failures. Overly broad defaults can compile unneeded drivers into multi-platform kernels. The common helper has no user prompt, so every concrete symbol must remember to select it or the per-SoC object may miss shared infrastructure assumptions.

## Test/Build Signals
Key build signals are expected `CONFIG_PINCTRL_*` values in generated kernel configs and corresponding object inclusion in the Sunxi pinctrl directory. For platform validation, boot logs should show the appropriate pinctrl driver binding to the PIO or R-PIO compatible, and GPIO/pinmux consumers should defer less or not at all once pinctrl is present.
