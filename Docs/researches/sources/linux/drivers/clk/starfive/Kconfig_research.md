# Research: sources/linux/drivers/clk/starfive/Kconfig

## Purpose
This Kconfig file defines the StarFive clock-driver feature matrix for JH7100 and JH7110 families, including the shared JH71X0 helper layer and domain-specific subdrivers.

## Important APIs/Data Structures
The important “structures” here are Kconfig symbols: `CLK_STARFIVE_JH71X0`, `CLK_STARFIVE_JH7100`, `CLK_STARFIVE_JH7100_AUDIO`, `CLK_STARFIVE_JH7110_PLL`, `CLK_STARFIVE_JH7110_SYS`, `CLK_STARFIVE_JH7110_AON`, `CLK_STARFIVE_JH7110_STG`, `CLK_STARFIVE_JH7110_ISP`, and `CLK_STARFIVE_JH7110_VOUT`.

## Control Flow
There is no runtime control flow. During configuration, selecting SoC-specific symbols pulls in shared pieces and some non-clock dependencies such as `AUXILIARY_BUS`, `RESET_STARFIVE_JH7110`, and `JH71XX_PMU` constraints.

## Dependencies
The file depends on Kconfig infrastructure and on architecture symbols such as `ARCH_STARFIVE`, `COMPILE_TEST`, and `RESET_CONTROLLER`.

## Integration Points
This file is the feature gate for the StarFive directory. It determines which source files from `drivers/clk/starfive` are compiled and whether JH7110 system clocks can rely on the PLL and reset infrastructure.

## Risks
Incorrect dependency wiring can build drivers without required runtime providers, especially the JH7110 domain drivers that depend on the system clock driver and, for ISP/VOUT, PMU support. Hidden symbol `CLK_STARFIVE_JH71X0` also means helper code availability is controlled indirectly.

## Test/Build Signals
Configuration tests should verify that each symbol enables the intended object file set and that `COMPILE_TEST` builds succeed on non-StarFive architectures. Dependency breakage will show up as missing symbols or impossible Kconfig combinations.
