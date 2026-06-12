# Research: sources/linux/drivers/ntb/hw/mscc/Makefile

## Purpose
This Makefile connects the Microsemi Switchtec NTB implementation to Kbuild. It builds the Switchtec NTB object when `CONFIG_NTB_SWITCHTEC` is enabled.

## Important APIs/Data Structures
The sole build rule is `obj-$(CONFIG_NTB_SWITCHTEC) += ntb_hw_switchtec.o`. This declares `ntb_hw_switchtec.o` as the target object for built-in or module builds.

## Control Flow
Kbuild evaluates `CONFIG_NTB_SWITCHTEC`; if it is `y` or `m`, the Switchtec NTB source is compiled and linked into the corresponding kernel or module output. If unset, the object is skipped.

## Dependencies
The Makefile depends on the Kconfig symbol from `Kconfig` and on the `ntb_hw_switchtec.c` source file in the same directory. That source file is outside this work item and was not analyzed here.

## Integration Points
The parent NTB hardware build includes this Makefile. The built object depends on the Kconfig file selecting `PCI_SW_SWITCHTEC`, which provides the shared Switchtec hardware interface expected by the implementation.

## Risks
There is no composite object list here; the object name must match the implementation source. Adding helper objects for Switchtec would require converting this to a composite target or adding more object rules.

## Test/Build Signals
With `CONFIG_NTB_SWITCHTEC=m`, Kbuild should produce a Switchtec NTB module object. With `CONFIG_NTB_SWITCHTEC=y`, it should link the object into the built-in kernel tree. An unset symbol should produce no build output from this Makefile.
