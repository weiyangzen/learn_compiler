# Research: sources/linux/drivers/pinctrl/mvebu/Kconfig

## Purpose

This Kconfig fragment defines Marvell MVEBU pinctrl build symbols for the shared MVEBU core and several SoC-specific pinctrl drivers.

## Important APIs/Data Structures

- `PINCTRL_MVEBU` is the shared core symbol and selects `PINMUX` and `PINCONF`.
- SoC-specific symbols include `PINCTRL_DOVE`, `PINCTRL_KIRKWOOD`, `PINCTRL_ARMADA_370`, `PINCTRL_ARMADA_375`, `PINCTRL_ARMADA_38X`, `PINCTRL_ARMADA_39X`, `PINCTRL_ARMADA_AP806`, `PINCTRL_ARMADA_CP110`, `PINCTRL_ARMADA_XP`, `PINCTRL_ORION`, and `PINCTRL_AC5`.
- `PINCTRL_ARMADA_37XX` is separate from the shared `PINCTRL_MVEBU` core and selects `GENERIC_PINCONF`, `MFD_SYSCON`, `PINCONF`, and `PINMUX`.
- `PINCTRL_DOVE` also selects `MFD_SYSCON`.

## Control Flow

- Enabling most MVEBU SoC symbols selects `PINCTRL_MVEBU`, causing the shared core object and corresponding SoC object to build.
- Enabling `PINCTRL_ARMADA_37XX` builds its standalone driver path without selecting `PINCTRL_MVEBU`.
- The adjacent Makefile maps these symbols to object files.

## Dependencies

- This fragment itself lists no architecture dependencies; symbols are expected to be selected by architecture/platform Kconfig elsewhere.
- Shared MVEBU SoC drivers depend on the common MVEBU pinctrl implementation.
- Armada 37xx depends on generic pinconf/pinmux and syscon support.

## Integration Points

- Architecture Kconfig selects the appropriate SoC symbol for the target platform.
- The Makefile consumes these symbols to include `pinctrl-mvebu.o` and SoC-specific objects.
- Runtime binding comes from OF match tables in each compiled SoC file.

## Risks

- Most symbols are bare `bool` entries with no prompt here, so they must be selected correctly by platform code.
- Armada 37xx uses a different implementation path from other MVEBU drivers; assuming shared-core behavior for it would be wrong.
- Missing a `select PINCTRL_MVEBU` in a new shared-core SoC symbol would omit the common object.

## Test/Build Signals

- Build signal: enabling a shared-core SoC symbol should build both `pinctrl-mvebu.o` and that SoC object.
- Build signal: enabling `PINCTRL_ARMADA_37XX` should build `pinctrl-armada-37xx.o` and required generic pinctrl/syscon support.
- Config signal: platform defconfigs should select exactly the SoC pinctrl symbols needed by their DT compatibles.
