# Research: sources/linux/net/nfc/nci/Kconfig

## Purpose

`Kconfig` declares build-time configuration options for the NFC Controller Interface core and its SPI/UART transport support.

## Important APIs and Data Structures

- `CONFIG_NFC_NCI` enables the NCI protocol layer as built-in or module `nci`.
- `CONFIG_NFC_NCI_SPI` enables NCI over SPI and selects `CRC_CCITT`.
- `CONFIG_NFC_NCI_UART` enables NCI over UART.

## Control Flow

The configuration flow is dependency driven: NCI core depends on `NFC`; SPI support depends on `NFC_NCI && SPI`; UART support depends on `NFC_NCI && TTY`. User selections control which objects the NCI Makefile builds.

## Dependencies

The file depends on the broader NFC, SPI, TTY, and CRC_CCITT Kconfig symbols being available in the kernel configuration tree.

## Integration Points

Its symbols are consumed by `sources/linux/net/nfc/nci/Makefile` to build `nci.o`, `nci_spi.o`, and `nci_uart.o`. Driver Kconfigs outside this listed set can depend on these symbols when selecting an NCI transport.

## Risks

Transport options are unavailable unless both NCI core and the relevant bus subsystem are enabled. SPI explicitly selects CRC support; UART has no additional selected helper here. Misconfigured dependencies would surface as missing transport symbols or unresolved CRC use.

## Test and Build Signals

Signals include menu visibility under NFC, successful builds for `CONFIG_NFC_NCI=y/m`, `CONFIG_NFC_NCI_SPI=y/m` with SPI and CRC_CCITT, and `CONFIG_NFC_NCI_UART=y/m` with TTY.
