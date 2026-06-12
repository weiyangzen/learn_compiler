# Research: sources/linux/drivers/eisa/Kconfig

## Purpose
This Kconfig file defines the configuration surface for Linux EISA bus support and its root-discovery variants. It gates core EISA support, VLB priming, PCI-to-EISA bridge support, a virtual root device, and the optional EISA ID-to-name database.

## Important APIs and Data Structures
The key configuration symbols are `HAVE_EISA`, `EISA`, `EISA_VLB_PRIMING`, `EISA_PCI_EISA`, `EISA_VIRTUAL_ROOT`, and `EISA_NAMES`. These symbols control compilation of the EISA bus core, bridge/root providers, and generated device-name database.

## Control Flow
Kconfig flow starts with architecture/platform code selecting `HAVE_EISA`. If enabled, users can select `EISA`, which reveals subordinate options. `EISA_PCI_EISA` defaults to enabled where PCI and EISA are present outside PARISC. `EISA_VIRTUAL_ROOT` defaults to enabled on x86 EISA systems, and `EISA_NAMES` defaults enabled for readable device names.

## Dependencies
`EISA` depends on `HAVE_EISA`. `EISA_VLB_PRIMING` depends on `X86 && EISA`. `EISA_PCI_EISA` depends on `!PARISC && PCI && EISA`. `EISA_VIRTUAL_ROOT` depends on `EISA && X86`. `EISA_NAMES` depends on `EISA`.

## Integration Points
The symbols are consumed by `drivers/eisa/Makefile` and by preprocessor conditionals in `eisa-bus.c` and `virtual_root.c`. They also determine whether `devlist.h` is generated from `eisa.ids`.

## Risks
The help text explicitly warns that virtual-root probing outside x86 can crash, reflected by the dependency. Enabling VLB priming performs legacy I/O writes while reading signatures, so it should remain opt-in except for known VLB cards.

## Test and Build Signals
Build signals are object inclusion in `drivers/eisa/Makefile` and successful generation of `devlist.h` when `EISA_NAMES` is enabled. Runtime signals are EISA bus registration and root probing logs when a root provider is compiled and initialized.
