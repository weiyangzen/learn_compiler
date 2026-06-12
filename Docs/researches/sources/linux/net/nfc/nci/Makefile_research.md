# Research: sources/linux/net/nfc/nci/Makefile

## Purpose

`Makefile` defines the object composition for the Linux NFC NCI layer and its SPI/UART transport modules.

## Important APIs and Data Structures

- `obj-$(CONFIG_NFC_NCI) += nci.o` builds the core NCI module.
- `nci-objs := core.o data.o lib.o ntf.o rsp.o hci.o` composes the core module.
- `nci_spi-y += spi.o` and `obj-$(CONFIG_NFC_NCI_SPI) += nci_spi.o` build SPI transport support.
- `nci_uart-y += uart.o` and `obj-$(CONFIG_NFC_NCI_UART) += nci_uart.o` build UART transport support.

## Control Flow

Kbuild expands the selected config symbols into module or built-in objects. The core module always includes command/data/notification/response/HCI support when `CONFIG_NFC_NCI` is enabled.

## Dependencies

The Makefile depends on the Kconfig symbols from the adjacent `Kconfig` and on the listed C source files existing in the NCI directory.

## Integration Points

It ties `core.c`, `data.c`, `lib.c`, `ntf.c`, `rsp.c`, and `hci.c` into one NCI core module. Optional transport objects can be loaded independently when their config symbols are enabled.

## Risks

Adding a required NCI core source without updating `nci-objs` would create unresolved symbols. Transport files are not part of the core object, so shared helpers must be exported or placed in `nci.o` if needed by transport modules.

## Test and Build Signals

Signals include successful Kbuild for built-in and modular NCI core, correct `nci.ko` composition, optional `nci_spi.ko` and `nci_uart.ko` generation, and no unresolved symbols between core and transport modules.
