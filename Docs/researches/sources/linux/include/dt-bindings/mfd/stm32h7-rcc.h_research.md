# Research: sources/linux/include/dt-bindings/mfd/stm32h7-rcc.h

## Purpose
Defines reset IDs for STM32H7 RCC device-tree bindings.

## Important APIs/Data Structures
The public surface lists RCC bit positions for AHB3, AHB1, AHB2, AHB4, APB3, APB1L, APB1H, APB2, and APB4, plus helper macros such as `STM32H7_AHB3_RESET(bit)` that convert bit names to global reset-controller IDs.

## Control Flow
DTS reset specifiers expand the helper macros, and the STM32H7 RCC reset provider uses the encoded ID to select the correct reset register and bit.

## Dependencies
Self-contained; depends on STM32H7 RCC reset register offsets and bit assignments.

## Integration Points
Integrated by STM32H7 board/device DTS files and peripheral drivers that consume reset controls from the RCC provider.

## Risks
Only reset helpers are present, unlike F4/F7 headers that also expose clock helpers. Using these IDs as generic clock IDs would be incorrect.

## Test/Build Signals
Signals include successful DT compilation, reset-controller lookup by peripherals, and correct deassertion of MDMA, GPIO, USB, Ethernet, timers, serial, and display-related blocks during probe.
