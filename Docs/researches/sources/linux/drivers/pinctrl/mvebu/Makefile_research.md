# Research: sources/linux/drivers/pinctrl/mvebu/Makefile

## Purpose

This Makefile maps MVEBU pinctrl Kconfig symbols to the shared core and SoC-specific object files.

## Important APIs/Data Structures

- `obj-$(CONFIG_PINCTRL_MVEBU) += pinctrl-mvebu.o` builds the shared MVEBU pinctrl core.
- `obj-$(CONFIG_PINCTRL_ARMADA_370) += pinctrl-armada-370.o`, `obj-$(CONFIG_PINCTRL_ARMADA_375) += pinctrl-armada-375.o`, and `obj-$(CONFIG_PINCTRL_ARMADA_38X) += pinctrl-armada-38x.o` build shared-core Armada descriptors.
- `obj-$(CONFIG_PINCTRL_ARMADA_37XX) += pinctrl-armada-37xx.o` builds the standalone Armada 37xx driver.
- Additional entries map Dove, Kirkwood, Armada 39x/AP806/CP110/XP, Orion, and AC5 objects.

## Control Flow

- Kbuild includes object files according to resolved `CONFIG_PINCTRL_*` symbols.
- Shared-core SoC symbols rely on Kconfig selecting `PINCTRL_MVEBU` so both the common core and SoC descriptor object are built.
- Armada 37xx is built directly from its own symbol.

## Dependencies

- Symbol definitions are in the adjacent `Kconfig`.
- Object names correspond to C source files in the same directory.
- The shared-core SoC object files depend on declarations from the MVEBU common implementation.

## Integration Points

- Platform Kconfig and defconfigs indirectly control this Makefile.
- OF match tables in the built object files determine runtime binding.
- The Makefile is the build link between SoC selection and driver availability.

## Risks

- Adding a new MVEBU driver requires a synchronized Kconfig symbol and Makefile object line.
- Shared-core drivers will fail to link if their SoC symbol is enabled without `PINCTRL_MVEBU`.
- Armada 37xx looks similar by name but does not use the shared `pinctrl-mvebu.o` object path.

## Test/Build Signals

- Build signal: enabling `CONFIG_PINCTRL_AC5` should compile both `pinctrl-mvebu.o` and `pinctrl-ac5.o`.
- Build signal: enabling `CONFIG_PINCTRL_ARMADA_37XX` should compile `pinctrl-armada-37xx.o`.
- Failure signal: missing object or unresolved shared-core symbols indicate Kconfig/Makefile mismatch.
