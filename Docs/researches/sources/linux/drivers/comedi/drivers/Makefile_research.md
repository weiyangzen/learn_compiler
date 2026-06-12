# Research: sources/linux/drivers/comedi/drivers/Makefile

## Purpose
This makefile is the build manifest for individual Comedi driver and helper objects under `drivers/comedi/drivers`. It controls which helper modules and low-level drivers become part of the kernel build based on Kconfig symbols.

## Important APIs/Data Structures
- `obj-$(CONFIG_...) += file.o`: standard Kbuild object selection mechanism.
- `ccflags-$(CONFIG_COMEDI_DEBUG) := -DDEBUG`: injects a compile-time debug define for this directory.
- Composite object definition `ni_routing-objs += ...`: groups multiple source files into the `ni_routing.o` module.
- Relevant entries for this work item include:
  - `obj-$(CONFIG_COMEDI_8255_PCI) += 8255_pci.o`
  - `obj-$(CONFIG_COMEDI_ADDI_WATCHDOG) += addi_watchdog.o`
  - `obj-$(CONFIG_COMEDI_ADDI_APCI_1032) += addi_apci_1032.o`
  - `obj-$(CONFIG_COMEDI_ADDI_APCI_1500) += addi_apci_1500.o`
  - `obj-$(CONFIG_COMEDI_ADDI_APCI_1516) += addi_apci_1516.o`
  - `obj-$(CONFIG_COMEDI_ADDI_APCI_1564) += addi_apci_1564.o`
  - `obj-$(CONFIG_COMEDI_ADDI_APCI_16XX) += addi_apci_16xx.o`
  - `obj-$(CONFIG_COMEDI_ADDI_APCI_2032) += addi_apci_2032.o`
  - `obj-$(CONFIG_COMEDI_ADDI_APCI_2200) += addi_apci_2200.o`
  - `obj-$(CONFIG_COMEDI_ADDI_APCI_3120) += addi_apci_3120.o`
  - `obj-$(CONFIG_COMEDI_ADDI_APCI_3501) += addi_apci_3501.o`
  - `obj-$(CONFIG_COMEDI_ADDI_APCI_3XXX) += addi_apci_3xxx.o`
  - `obj-$(CONFIG_COMEDI_ADL_PCI6208) += adl_pci6208.o`
  - `obj-$(CONFIG_COMEDI_ADL_PCI7250) += adl_pci7250.o`
  - `obj-$(CONFIG_COMEDI_ADL_PCI7X3X) += adl_pci7x3x.o`
  - `obj-$(CONFIG_COMEDI_ADL_PCI8164) += adl_pci8164.o`
  - `obj-$(CONFIG_COMEDI_8255_SA) += 8255.o`

## Control Flow
There is no runtime control flow; Kbuild parses this file during kernel build planning. Selected Kconfig options cause object files to be compiled and linked into modules or built-ins. The bottom of the file also selects shared helper objects such as `comedi_8254.o`, `comedi_8255.o`, and common NI routing code that low-level drivers rely on.

## Dependencies
- Linux Kbuild semantics.
- Matching Kconfig symbols defined elsewhere in the kernel tree.
- Source/object file naming consistency across the Comedi subtree.

## Integration Points
This file is the integration map that ties the researched source files into the kernel build. If a driver is missing from here, its source will not build regardless of code correctness. Shared helpers such as `addi_watchdog.o` and `comedi_8255.o` are wired here so multiple low-level drivers can reuse them.

## Risks
- Misconfigured or missing `CONFIG_COMEDI_*` symbols silently omit drivers from the build.
- Helper object omissions can create unresolved symbol failures in dependent modules.
- Directory-wide `-DDEBUG` can change logging behavior across all drivers in this folder when enabled.

## Test/Build Signals
- The primary signal is whether the intended object appears in the build when its Kconfig symbol is enabled.
- Link-time unresolved symbol errors would usually indicate missing helper selections here.
- This file also shows which researched drivers are standalone wrappers versus shared helpers.
