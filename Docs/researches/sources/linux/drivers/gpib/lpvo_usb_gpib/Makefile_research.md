# Research: sources/linux/drivers/gpib/lpvo_usb_gpib/Makefile

## Purpose
This Makefile adds the LPVO USB GPIB driver to the kernel build.

## Important APIs/data structures
The rule `obj-$(CONFIG_GPIB_LPVO) += lpvo_usb_gpib.o` binds the driver object to `CONFIG_GPIB_LPVO`.

## Control flow
There is no runtime control flow. Kbuild compiles the object when the configuration symbol is enabled.

## Dependencies
The rule depends on Kbuild, a matching Kconfig symbol, USB support, and gpib_common dependencies selected elsewhere.

## Integration points
It integrates `lpvo_usb_gpib.c` into the GPIB driver subtree as a module or built-in object.

## Risks
The Makefile does not encode that the driver needs USB and gpib_common symbols; incorrect Kconfig dependencies would surface as compile/link errors.

## Test/build signals
`CONFIG_GPIB_LPVO=m` should produce `lpvo_usb_gpib.ko`; enabling it built-in should link the object into the kernel.
