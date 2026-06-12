# Research: sources/linux/drivers/pinctrl/nuvoton/Makefile

## Purpose
This Makefile maps Nuvoton pinctrl Kconfig symbols to object files. It is the build-system bridge between configuration choices in `Kconfig` and the driver sources compiled for each Nuvoton SoC family.

## Important APIs and Data Structures
- `obj-$(CONFIG_PINCTRL_WPCM450) += pinctrl-wpcm450.o`: builds WPCM450 support when enabled.
- `obj-$(CONFIG_PINCTRL_NPCM7XX) += pinctrl-npcm7xx.o`: builds NPCM7XX support.
- `obj-$(CONFIG_PINCTRL_NPCM8XX) += pinctrl-npcm8xx.o`: builds NPCM8XX support.
- `obj-$(CONFIG_PINCTRL_MA35) += pinctrl-ma35.o`: builds the common MA35 implementation.
- `obj-$(CONFIG_PINCTRL_MA35D1) += pinctrl-ma35d1.o`: builds the MA35D1 SoC pin table and platform driver.

## Control Flow
The kernel build system expands each `obj-$(CONFIG_...)` assignment according to the resolved Kconfig value. For MA35D1, enabling `CONFIG_PINCTRL_MA35D1=y` also selects `CONFIG_PINCTRL_MA35=y`, so both the common MA35 object and MA35D1 SoC object are linked.

No runtime control flow exists in this file; it is purely declarative build metadata.

## Dependencies
- Depends on symbols declared in the sibling `Kconfig` file.
- The MA35D1 object depends on public interfaces from `pinctrl-ma35.h` and the common implementation in `pinctrl-ma35.o`.
- The object names must match source filenames in this directory.

## Integration Points
- Integrated into the parent kernel pinctrl build through the Nuvoton subdirectory.
- Provides the build connection for `PINCTRL_MA35` and `PINCTRL_MA35D1`, ensuring common code and SoC-specific data are compiled together.
- Supports built-in or module builds according to each symbol's Kconfig type. MA35/MA35D1 are bool in this snapshot, so they build as built-in when enabled.

## Risks
- If a Kconfig symbol is renamed without updating this file, the source will stop building.
- If `PINCTRL_MA35D1` were ever changed to tristate while `PINCTRL_MA35` remains bool or uses built-in init assumptions, link/init behavior would need review.
- Adding a new MA35-family SoC requires a new object mapping and likely a Kconfig symbol selecting `PINCTRL_MA35`.

## Test and Build Signals
- With `CONFIG_PINCTRL_MA35=y`, `pinctrl-ma35.o` should appear in the build.
- With `CONFIG_PINCTRL_MA35D1=y`, both `pinctrl-ma35.o` and `pinctrl-ma35d1.o` should appear.
- `make drivers/pinctrl/nuvoton/` or a full kernel build with the relevant configs should fail quickly if object names or symbol mappings are wrong.
