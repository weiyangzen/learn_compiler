# Research: sources/linux/drivers/pinctrl/cirrus/Kconfig

## Purpose
This Kconfig fragment defines Cirrus Logic pinctrl driver selections for CS42L43, Lochnagar, and Madera-family codecs. It exposes user-selectable CS42L43 and Lochnagar drivers and hidden symbols used by Madera MFD selections.

## Important APIs/Data Structures
The key config symbols are `PINCTRL_CS42L43`, `PINCTRL_LOCHNAGAR`, `PINCTRL_MADERA`, and chip-specific booleans `PINCTRL_CS47L15`, `PINCTRL_CS47L35`, `PINCTRL_CS47L85`, `PINCTRL_CS47L90`, and `PINCTRL_CS47L92`. CS42L43 and Lochnagar select `GPIOLIB`, `PINMUX`, `PINCONF`, and `GENERIC_PINCONF`; Madera selects `PINMUX` and `GENERIC_PINCONF`.

## Control Flow
Kconfig enables CS42L43 only when `MFD_CS42L43` is available and Lochnagar only with `MFD_LOCHNAGAR` and not `MIPS`. The Madera symbol is hidden and expected to be selected by Madera MFD options, with chip-specific booleans controlling which data objects are linked.

## Dependencies
This fragment depends on MFD symbols for parent devices, pinctrl/gpio subsystems selected by each option, and the architecture exclusion for Lochnagar due to a symbol clash noted in the comment.

## Integration Points
The Cirrus Makefile consumes these symbols to compile standalone drivers and compose the `pinctrl-madera.o` multi-object module. Parent MFD drivers are responsible for creating the platform devices that these pinctrl drivers bind to.

## Risks
Hidden Madera chip symbols must match the parent MFD's possible device types; otherwise the common Madera probe can return `-ENODEV` for a supported codec. The Lochnagar `!MIPS` dependency documents a naming clash, so changing driver symbols or includes could affect build reachability.

## Test/Build Signals
Expected build checks include enabling CS42L43, Lochnagar, and each Madera chip symbol under compile-test-compatible configs. Kconfig visibility should show CS42L43/Lochnagar prompts only when their MFD dependencies are met.
