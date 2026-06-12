# Research: sources/linux/drivers/nfc/microread/Kconfig

## Purpose
This file defines Kconfig symbols for the Inside Secure Microread NFC HCI core and its I2C and MEI transports.

## Important APIs/Data Structures
`NFC_MICROREAD` is the hidden core symbol that selects `CRC_CCITT`. `NFC_MICROREAD_I2C` is visible, depends on `NFC_HCI && I2C && NFC_SHDLC`, selects the core, and builds `microread_i2c`. `NFC_MICROREAD_MEI` is visible, depends on `NFC_HCI && NFC_MEI_PHY`, selects the core, and builds `microread_mei`.

## Control Flow
There is no runtime flow. Selecting a transport pulls in the shared Microread HCI implementation, with the I2C transport using SHDLC LLC and the MEI transport using the reusable MEI PHY.

## Dependencies
The core requires CRC-CCITT because Type 1 transceive code appends CRC. I2C requires the I2C subsystem plus NFC SHDLC LLC. MEI requires `NFC_MEI_PHY`, which itself requires Intel MEI and NFC HCI.

## Integration Points
Symbols are consumed by `microread/Makefile`. `microread.c` implements the core and exports probe/remove; `i2c.c` and `mei.c` implement transport drivers that select and call the core.

## Risks
If transport dependency rules drift from the source includes and LLC names, modular builds can fail or users can select unsupported combinations. The hidden core symbol should remain transport-selected to avoid a core module without a binding transport.

## Test/Build Signals
Configuration tests should verify `microread.o` is built whenever either transport is enabled, `microread_i2c.o` requires SHDLC, and `microread_mei.o` requires the MEI PHY.
