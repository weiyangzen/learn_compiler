# Research: sources/linux/drivers/pinctrl/visconti/Makefile

## Purpose
This Makefile connects Visconti pinctrl Kconfig symbols to object files. It ensures the shared implementation and the TMPV7700 data driver are compiled under the correct configuration symbols.

## Important APIs/Data Structures
The two object rules are `obj-$(CONFIG_PINCTRL_VISCONTI) += pinctrl-common.o` and `obj-$(CONFIG_PINCTRL_TMPV7700) += pinctrl-tmpv7700.o`. These are build-system declarations rather than runtime APIs.

## Control Flow
During kernel build, Kbuild expands each `obj-$()` entry based on the resolved Kconfig value. Enabling the TMPV7700 driver selects the common symbol through Kconfig, so both objects are expected to be included.

## Dependencies
The Makefile depends on the Kconfig file in this directory for symbol values. `pinctrl-tmpv7700.o` depends on symbols from `pinctrl-common.o`, especially `visconti_pinctrl_probe()`.

## Integration Points
This file integrates the Visconti directory into the kernel build. It maps the shared/common C file and the SoC C file into the final built-in image or object set according to configuration.

## Risks
If a future SoC object is added without selecting `PINCTRL_VISCONTI`, it can link against a missing common implementation. Conversely, compiling the common object without any SoC user is harmless but unnecessary.

## Test/Build Signals
A build with `CONFIG_PINCTRL_TMPV7700=y` should compile both `pinctrl-common.o` and `pinctrl-tmpv7700.o`. Compile-test coverage should verify the object rules work outside the native Visconti architecture.
