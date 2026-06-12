# Research: sources/linux/include/dt-bindings/mfd/at91-usart.h

## Purpose
Supplies mode constants for AT91 USART device-tree bindings.

## Important APIs/Data Structures
The API is two mode values: `AT91_USART_MODE_SERIAL` and `AT91_USART_MODE_SPI`.

## Control Flow
DTS selects one mode, and the AT91 USART/Flexcom-capable driver interprets the integer when deciding whether the hardware block is configured as a serial port or SPI controller.

## Dependencies
Self-contained; depends on AT91 USART hardware supporting alternate operating modes.

## Integration Points
Used by AT91 SoC device trees and the USART driver binding properties that disambiguate serial and SPI use.

## Risks
Only two valid values exist, so invalid cells are likely schema or probe errors. Reusing a USART node in the wrong mode can reserve the wrong driver and pins.

## Test/Build Signals
Signals include dtbs_check coverage for the mode property and successful probe of either serial or SPI users on AT91 boards.
