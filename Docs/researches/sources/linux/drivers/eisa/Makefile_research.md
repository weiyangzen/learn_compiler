# Research: sources/linux/drivers/eisa/Makefile

## Purpose
This Makefile maps EISA Kconfig symbols to built objects and generates the EISA device-name header used by the bus core. It keeps the virtual root object last so real bridge providers initialize first.

## Important APIs and Data Structures
The key build targets are `eisa-bus.o`, `pci_eisa.o`, `virtual_root.o`, and generated `devlist.h`. The `quiet_cmd_eisaid`/`cmd_eisaid` rule transforms `eisa.ids` entries into `EISA_DEVINFO()` initializer lines.

## Control Flow
When `CONFIG_EISA` is enabled, `eisa-bus.o` is built and `devlist.h` is generated. When `CONFIG_EISA_PCI_EISA` is enabled, `pci_eisa.o` is built. When `CONFIG_EISA_VIRTUAL_ROOT` is enabled, `virtual_root.o` is appended at the end. `eisa-bus.o` depends on generated `devlist.h`.

## Dependencies
The file depends on Kbuild infrastructure, `eisa.ids`, and `include/linux/device.h` as an input dependency for regenerating `devlist.h`. Its object choices depend on the EISA Kconfig symbols.

## Integration Points
Generated `devlist.h` is included by `eisa-bus.c` under `CONFIG_EISA_NAMES`. Object ordering integrates root providers with initcall ordering expectations: the virtual root is intentionally last.

## Risks
The sed transformation assumes `eisa.ids` lines follow a seven-alphanumeric-ID plus quoted-name format. Bad input formatting can silently omit entries. Moving `virtual_root.o` earlier could make the fallback root claim resources before a real bridge provider.

## Test and Build Signals
Signals include `GEN drivers/eisa/devlist.h` in verbose builds, successful compilation of `eisa-bus.o`, and presence of `pci_eisa.o` or `virtual_root.o` only under their corresponding config symbols.
