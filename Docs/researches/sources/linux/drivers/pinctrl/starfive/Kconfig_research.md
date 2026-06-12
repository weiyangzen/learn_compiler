# Research: sources/linux/drivers/pinctrl/starfive/Kconfig

## Purpose
This Kconfig file exposes StarFive pinctrl driver options for JH7100 and JH7110 controllers. It controls whether the build includes the standalone JH7100 driver, the shared JH7110 core, and the JH7110 SYS/AON instance drivers.

## Important APIs/Data Structures
The relevant symbols are `PINCTRL_STARFIVE_JH7100`, `PINCTRL_STARFIVE_JH7110`, `PINCTRL_STARFIVE_JH7110_SYS`, and `PINCTRL_STARFIVE_JH7110_AON`. The JH7110 core symbol is `bool` and hidden; SYS and AON select it.

Each enabled driver selects the generic pinctrl group/function/config infrastructure and GPIO support. The GPIO IRQ-capable drivers also select `GPIOLIB_IRQCHIP`.

## Control Flow
There is no runtime control flow. Configuration selection determines Makefile object inclusion. `PINCTRL_STARFIVE_JH7100` and the two visible JH7110 instance symbols default to `SOC_STARFIVE`, while all visible options support `COMPILE_TEST` and require `OF`.

## Dependencies
The visible StarFive symbols depend on `SOC_STARFIVE || COMPILE_TEST` and Open Firmware. The hidden JH7110 core depends indirectly through SYS/AON selection. Generic pinctrl and gpiolib symbols are selected rather than depended on, making these drivers bring in the infrastructure they require.

## Integration Points
The Makefile consumes these symbols to build `pinctrl-starfive-jh7100.o`, `pinctrl-starfive-jh7110.o`, `pinctrl-starfive-jh7110-sys.o`, and `pinctrl-starfive-jh7110-aon.o`. Board/device-tree integration is described by the help text as pin control plus GPIO and interrupt support.

## Risks
`PINCTRL_STARFIVE_JH7110` is selected by both SYS and AON, so the core object can be built when either instance is enabled. If one instance is built as a module and another built-in in unusual configurations, symbol visibility and object linkage should be checked carefully. The visible symbols default to the SoC platform, so defconfig changes can alter built-in driver coverage.

## Test/Build Signals
Configuration tests should cover JH7100 alone, JH7110 SYS alone, JH7110 AON alone, and both JH7110 instances. `COMPILE_TEST` builds are useful for catching generic pinctrl/gpiolib API drift even off StarFive hardware.
