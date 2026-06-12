# Research: sources/linux/drivers/pinctrl/stm32/Kconfig

## Purpose
This Kconfig file controls STM32 pinctrl driver selection, including the shared STM32 core, multiple SoC-specific pin-table drivers, and the STM32 Hardware Debug Port driver.

## Important APIs/Data Structures
The top-level block is gated by `ARCH_STM32 || COMPILE_TEST`. `PINCTRL_STM32` is a hidden tristate core selected by SoC-specific symbols. Visible SoC symbols include STM32F429, F469, F746, F769, H743, MP135, MP157, and MP257. `PINCTRL_STM32_HDP` selects a separate HDP pinctrl/GPIO driver.

The core selects `PINMUX`, `GENERIC_PINCONF`, `GPIOLIB`, `IRQ_DOMAIN_HIERARCHY`, and `MFD_SYSCON`. HDP selects `PINMUX`, `GENERIC_PINCONF`, `GPIOLIB`, and `GPIO_GENERIC`.

## Control Flow
There is no runtime flow. Kconfig choices determine which objects the Makefile compiles. Most SoC-specific options default to their matching machine symbol; MP257 defaults for MP25 or STM32 ARM64; HDP defaults on STM32 except single ARMv7-M builds.

## Dependencies
Every visible pinctrl option depends on OF and HAS_IOMEM where appropriate. The hidden core depends on OF and pulls in syscon support for IRQ mux programming in `pinctrl-stm32.c`.

## Integration Points
The Makefile maps these symbols to `pinctrl-stm32.o`, SoC-specific objects, and `pinctrl-stm32-hdp.o`. SoC-specific objects are expected to provide match data consumed by `stm32_pctl_probe()` from the core header.

## Risks
Because many options are bool while the core is tristate, configuration consistency depends on Kconfig selection rules. HDP is separate from the main core and can be enabled without `PINCTRL_STM32`. Adding a new SoC option must select `PINCTRL_STM32` and match the Makefile object mapping.

## Test/Build Signals
Use `COMPILE_TEST` to build each SoC selector and HDP. Defconfig tests should confirm the expected defaults for each machine symbol. Link tests should catch missing SoC-specific objects or missing references to exported core probe/suspend/resume helpers.
