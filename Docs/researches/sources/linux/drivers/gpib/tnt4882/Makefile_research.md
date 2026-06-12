# Research: sources/linux/drivers/gpib/tnt4882/Makefile

## Purpose
This Makefile builds the National Instruments PCI/ISA/PCMCIA TNT4882-compatible GPIB driver. It defines `tnt4882.o` as a composite object made from the main GPIB driver and the MITE PCI-interface helper.

## Important APIs/data structures
- `obj-$(CONFIG_GPIB_NI_PCI_ISA) += tnt4882.o` enables the composite object when the NI PCI/ISA GPIB configuration symbol is selected.
- `tnt4882-objs := tnt4882_gpib.o mite.o` links the main driver and MITE helper into the final object.

## Control flow
Kbuild compiles `tnt4882_gpib.c` and `mite.c`, then links them into `tnt4882.o` whenever `CONFIG_GPIB_NI_PCI_ISA` is enabled as built-in or module.

## Dependencies
- Depends on the external Kconfig symbol `CONFIG_GPIB_NI_PCI_ISA`.
- Depends on `tnt4882_gpib.c`, `mite.c`, `mite.h`, and the GPIB/NEC7210/TNT4882 headers.

## Integration points
- Lets the main TNT4882 driver call MITE enumeration/setup functions in the same module.
- Module init/exit live in `tnt4882_gpib.c`; `mite.c` contributes helper functions and global MITE device state.

## Risks
- `mite.o` is always linked when the driver is enabled, even for ISA-only usage.
- If the source list and function references diverge, link-time errors will occur.

## Test/build signals
- With `CONFIG_GPIB_NI_PCI_ISA=y` or `m`, the build should produce `tnt4882.o` from both listed objects.
- Missing PCI/MITE helper symbols or duplicate definitions would appear at link time.
