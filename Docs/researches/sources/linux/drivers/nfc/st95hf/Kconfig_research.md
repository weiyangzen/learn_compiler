# Research: sources/linux/drivers/nfc/st95hf/Kconfig

## Purpose

This Kconfig fragment exposes the ST95HF NFC transceiver driver option.

## Important APIs/Data Structures

- `config NFC_ST95HF` is a tristate user-visible option.
- It depends on `SPI` and `NFC_DIGITAL`.
- Help text describes the driver as an SPI-connected ST95HF transceiver registered with the NFC digital core.

## Control Flow

There is no runtime flow. Selecting the symbol controls whether the ST95HF composite object is built in or as a module.

## Dependencies

The option depends on SPI infrastructure for physical communication and NFC digital core support for the upper NFC interface.

## Integration Points

The symbol is consumed by the local Makefile to build `st95hf.o` from `spi.o` and `core.o`. It is expected to be included from the parent NFC drivers Kconfig.

## Risks

If the implementation adds dependencies beyond SPI and NFC digital, this Kconfig must be updated or builds can fail. The help text is not indented as deeply as many Kconfig style examples, but it is syntactically usable.

## Test/Build Signals

Configuration tests should verify that the option is visible only when SPI and NFC digital support are available, and that `NFC_ST95HF=m` builds the ST95HF module.
