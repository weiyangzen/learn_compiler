# Research: sources/linux/include/linux/platform_data/brcmnand.h

## Purpose
Provides platform data for Broadcom NAND controller/chip setup.

## Important APIs/Data Structures
`struct brcmnand_platform_data` stores chip select, partition probe types, ECC step size, and ECC strength.

## Control Flow
The NAND driver consumes this data at probe to select the chip, parse partitions, and configure ECC geometry.

## Dependencies
No includes are present.

## Integration Points
Used by Broadcom NAND platform-device setup, MTD partition probing, and ECC configuration.

## Risks
Incorrect ECC geometry can make NAND data unreadable or reduce correction capability. Wrong chip select or partition probe list can prevent device discovery or partition exposure.

## Test/Build Signals
Build BRCMNAND and MTD users. Runtime tests should scan NAND, verify partition discovery, and run read/write/ECC correction checks.
