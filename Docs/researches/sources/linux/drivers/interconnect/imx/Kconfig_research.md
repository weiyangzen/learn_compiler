# Research: sources/linux/drivers/interconnect/imx/Kconfig

## Purpose
This Kconfig file defines the configuration gates for NXP i.MX interconnect support and the individual i.MX8M-family SoC drivers.

## Important APIs/Data Structures
It declares `INTERCONNECT_IMX` as the generic helper driver and `INTERCONNECT_IMX8MM`, `INTERCONNECT_IMX8MN`, `INTERCONNECT_IMX8MQ`, and `INTERCONNECT_IMX8MP` as SoC-specific modules. The SoC options depend on `INTERCONNECT_IMX`.

## Control Flow
Kconfig selection is simple dependency gating: first enable the common i.MX interconnect driver under `ARCH_MXC` or `COMPILE_TEST`, then optionally enable individual SoC drivers. The file does not use `select`, so required common code is modeled as a dependency.

## Dependencies
The common driver depends on `ARCH_MXC || COMPILE_TEST`. The SoC drivers depend on the common `INTERCONNECT_IMX` symbol and inherit its build availability.

## Integration Points
The symbols map to object rules in `imx/Makefile`; the platform drivers in `imx8mm.c`, `imx8mn.c`, `imx8mq.c`, and `imx8mp.c` all call common registration from `imx.c`.

## Risks
Because SoC options are separate tristates, a kernel can include the common helper without any specific platform driver. Missing help text for the individual SoC symbols gives minimal guidance to configurators.

## Test/Build Signals
`COMPILE_TEST` allows non-i.MX build coverage for the common driver. Successful builds require matching Makefile object names and dt-binding headers used by each SoC file.
