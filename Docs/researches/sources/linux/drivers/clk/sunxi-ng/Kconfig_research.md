# Research: sources/linux/drivers/clk/sunxi-ng/Kconfig

## Purpose
This Kconfig file is the feature-selection front door for the Allwinner `sunxi-ng` clock controller drivers. It defines the umbrella `SUNXI_CCU` option and the per-SoC symbols that decide which CCU/PRCM drivers are built.

## Important APIs/data structures
The operative interface is the set of config symbols:
- Core symbol `SUNXI_CCU`, which is `tristate`, depends on `ARCH_SUNXI || COMPILE_TEST`, selects `RESET_CONTROLLER`, and defaults on for `ARCH_SUNXI`.
- SoC symbols such as `SUN20I_D1_CCU`, `SUN20I_D1_R_CCU`, `SUN50I_A100_CCU`, `SUN50I_A100_R_CCU`, and `SUN4I_A10_CCU`.
- `SUN5I_CCU` is notable for being `bool` and requiring `SUNXI_CCU=y`, not a module.

## Control flow
The file expresses declarative build-time control flow. Enabling `SUNXI_CCU` opens the nested menu block; selecting a SoC symbol causes Kbuild to include its corresponding object from `Makefile`. `depends on` clauses gate visibility and prevent unsupported architecture combinations.

## Dependencies
Dependencies are explicit in Kconfig terms: architecture families (`ARM64`, `RISCV`, `MACH_SUN4I`, `MACH_SUN8I`, etc.), `COMPILE_TEST`, and the reset-controller framework through `select RESET_CONTROLLER`.

## Integration points
This file integrates directly with `sources/linux/drivers/clk/sunxi-ng/Makefile`, where each config symbol maps to one or more objects. It also ties these drivers into kernel menuconfig workflows and cross-architecture compile testing.

## Risks
Incorrect dependency expressions can hide valid drivers, expose invalid ones, or break allmodconfig coverage. The mixed use of `tristate` and `bool` is intentional but easy to mishandle if new SoCs are added by copy/paste.

## Test/build signals
The file is itself a build signal: successful `menuconfig`, `defconfig`, or `COMPILE_TEST` enablement depends on these symbols being coherent. There are no runtime tests here, but its defaults and dependencies shape which CCU drivers ever get compiled.
