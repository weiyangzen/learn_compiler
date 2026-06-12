# Research: sources/linux/include/dt-bindings/mfd/stm32f7-rcc.h

## Purpose
Defines reset and clock IDs for the STM32F7 RCC device-tree binding.

## Important APIs/Data Structures
The header lists per-bus bit positions for AHB1, AHB2, AHB3, APB1, and APB2 peripherals, plus helper macros such as `STM32F7_AHB1_RESET(bit)` and `STM32F7_AHB1_CLOCK(bit)` that transform bus-local bit names into global reset or clock specifier IDs.

## Control Flow
DTS clock and reset specifiers use these macros. The RCC driver receives the resulting integer IDs and maps them to RCC enable or reset registers by offset-derived numbering.

## Dependencies
Self-contained; values depend on STM32F7 RCC register layout and Linux clock/reset provider conventions.

## Integration Points
Used by STM32F7 SoC DTS files, peripheral clock consumers, reset consumers, and the RCC MFD/clock/reset provider.

## Risks
Helper macros encode register offsets into IDs, so using a raw bus bit where a reset ID is expected can target the wrong register range. The STM32F7 header contains a visible `STM32FF_RCC_AHB1_ETHMACPTP` spelling, so consumers should use defined names carefully.

## Test/Build Signals
Signals include dtc preprocessing of RCC macros, peripheral clock/reset lookup success, and runtime probe of GPIO, DMA, USB, Ethernet, timers, SPI, I2C, UART, display, and other RCC-gated devices.
