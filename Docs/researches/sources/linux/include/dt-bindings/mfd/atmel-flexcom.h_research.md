# Research: sources/linux/include/dt-bindings/mfd/atmel-flexcom.h

## Purpose
Defines mode constants for Atmel Flexcom multifunction blocks.

## Important APIs/Data Structures
The exported values are `ATMEL_FLEXCOM_MODE_USART`, `ATMEL_FLEXCOM_MODE_SPI`, and `ATMEL_FLEXCOM_MODE_TWI`.

## Control Flow
Device-tree data selects the desired child function. The Flexcom MFD layer configures the block mode before the USART, SPI, or I2C/TWI child driver binds.

## Dependencies
Self-contained and tied to Atmel/Microchip Flexcom mode encodings.

## Integration Points
Integrated by Flexcom parent nodes and their serial, SPI, and I2C child nodes in board DTS files.

## Risks
The mode numbers start at 1, not 0. A mismatch between mode, child compatible, and pinctrl selection can compile but leave the peripheral unusable.

## Test/Build Signals
Signals are successful DT validation, Flexcom parent probe, child-driver probe, and working bus transactions in the selected mode.
