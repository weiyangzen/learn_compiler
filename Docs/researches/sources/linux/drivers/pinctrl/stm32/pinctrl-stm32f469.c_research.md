# Research: sources/linux/drivers/pinctrl/stm32/pinctrl-stm32f469.c

## Purpose

This file defines the STM32F469 pinctrl description used by the common STM32 pinctrl driver. It is a SoC pin database rather than a behavioral driver: it lists the pins and alternate functions available on STM32F469 and registers those descriptions under the `st,stm32f469-pinctrl` device-tree compatible.

The table contains 159 pin descriptors spanning ports `PA` through `PK`, with logical pin IDs from 0 through 167 but with some IDs absent from the table. The alternate-function coverage emphasizes the STM32F469 feature set, including GPIO, timers, SPI/I2S, I2C, USART/UART, CAN, Ethernet, USB OTG, DCMI, FMC, LCD, SAI, SDIO, QUADSPI, debug functions, `EVENTOUT`, and `ANALOG`.

## Important APIs and Data Structures

- `static const struct stm32_desc_pin stm32f469_pins[]` is the authoritative STM32F469 pin/function array. It uses `PINCTRL_PIN` for Linux-visible pin IDs and names, wrapped in `STM32_PIN` with one or more `STM32_FUNCTION` entries.
- `STM32_FUNCTION(index, name)` stores a hardware alternate-function selector and one or more signal names. GPIO is function `0`, `EVENTOUT` is function `16`, and `ANALOG` is function `17`; SoC peripherals occupy the intervening selector values.
- `static struct stm32_pinctrl_match_data stm32f469_match_data` passes the pin array and `ARRAY_SIZE(stm32f469_pins)` to the shared STM32 pinctrl probe path.
- `static const struct of_device_id stm32f469_pctrl_match[]` associates `st,stm32f469-pinctrl` with the STM32F469 match data.
- `static struct platform_driver stm32f469_pinctrl_driver` provides the platform-driver shell and points `.probe` at `stm32_pctl_probe`.
- `stm32f469_pinctrl_init()` registers the driver through `arch_initcall`.

## Control Flow

During early kernel initialization, `stm32f469_pinctrl_init()` registers the platform driver. When the platform bus finds a device-tree node compatible with `st,stm32f469-pinctrl`, the OF match table provides `stm32f469_match_data` to `stm32_pctl_probe`. The shared probe code consumes the static pin table to create pinctrl groups/functions and GPIO-facing registration for the SoC.

All meaningful control flow after matching lives in the common STM32 pinctrl implementation. This file's executable path is limited to registering the platform driver and exposing match data through the OF table.

## Dependencies

The file includes `linux/init.h`, `linux/of.h`, and `linux/platform_device.h`. It depends on `pinctrl-stm32.h` for the STM32 pin descriptor types, macros, and shared probe function.

The content of the pin table depends on the STM32F469 hardware alternate-function specification. In particular, the added QUADSPI and LCD mappings compared with related F4 parts must match the silicon documentation, because the shared driver programs the numeric AF selector values directly.

## Integration Points

The device-tree binding is the main integration contract: boards must use `compatible = "st,stm32f469-pinctrl"` for this data to be selected. Peripheral pin states then resolve through the common STM32 parser against the `stm32f469_pins` descriptors.

This file integrates indirectly with many peripheral drivers by making valid pinmux names available for their board-level pinctrl states. The QUADSPI, LCD, FMC, DCMI, Ethernet, USB, serial, timer, and audio interfaces depend on the table matching the actual STM32F469 pinout.

## Risks

The most important risk is silent hardware misconfiguration from table mistakes. A wrong AF number or signal name can compile successfully but prevent a board peripheral from working. The sparse ID set is another risk: pin IDs reach 167 while only 159 descriptors are present, so code and tests should not assume array index equals hardware pin ID.

There is no local package-selection or package-gating logic. If a board selects a pin that is not bonded out on its package, this file will not catch the issue. Validation must therefore include board/package-level review in device trees.

Changing the compatible string, driver name, or match-data association would break probe for existing STM32F469 device trees. Adding or removing descriptors can alter user-visible pinctrl names and may affect downstream DTS files.

## Test and Build Signals

Build validation should compile the STM32 pinctrl driver with this file enabled and catch malformed macro initializers or missing shared symbols. Static inspection should verify that `stm32f469_match_data.npins` is derived from `ARRAY_SIZE(stm32f469_pins)` and that the OF match table references the correct match data.

Runtime signals include a successful probe of the `st,stm32f469-pinctrl` node, GPIO bank registration, and successful selection of representative pin states for QUADSPI, LCD, FMC, DCMI, Ethernet, USB, UART, SPI/I2S, I2C, and SDIO. Device-tree validation should look for pin/function lookup errors reported by the common STM32 pinctrl driver.
