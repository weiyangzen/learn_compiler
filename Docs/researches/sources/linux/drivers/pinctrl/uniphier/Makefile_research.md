# Research: sources/linux/drivers/pinctrl/uniphier/Makefile

## Purpose

This Makefile builds the UniPhier pinctrl common core and the selected SoC-specific pinctrl objects. It maps each `CONFIG_PINCTRL_UNIPHIER_*` child Kconfig symbol to the corresponding `pinctrl-uniphier-*.o` object.

## Important APIs/Data Structures

- `obj-y += pinctrl-uniphier-core.o` always includes the common core when this directory is entered by kbuild.
- Conditional object rules map SoC options to objects:
  - `CONFIG_PINCTRL_UNIPHIER_LD4` to `pinctrl-uniphier-ld4.o`
  - `CONFIG_PINCTRL_UNIPHIER_PRO4` to `pinctrl-uniphier-pro4.o`
  - `CONFIG_PINCTRL_UNIPHIER_SLD8` to `pinctrl-uniphier-sld8.o`
  - `CONFIG_PINCTRL_UNIPHIER_PRO5` to `pinctrl-uniphier-pro5.o`
  - `CONFIG_PINCTRL_UNIPHIER_PXS2` to `pinctrl-uniphier-pxs2.o`
  - `CONFIG_PINCTRL_UNIPHIER_LD6B` to `pinctrl-uniphier-ld6b.o`
  - `CONFIG_PINCTRL_UNIPHIER_LD11` to `pinctrl-uniphier-ld11.o`
  - `CONFIG_PINCTRL_UNIPHIER_LD20` to `pinctrl-uniphier-ld20.o`
  - `CONFIG_PINCTRL_UNIPHIER_PXS3` to `pinctrl-uniphier-pxs3.o`
  - `CONFIG_PINCTRL_UNIPHIER_NX1` to `pinctrl-uniphier-nx1.o`

## Control Flow

During kbuild, the core object is added through `obj-y`. For each SoC-specific symbol set to `y`, the corresponding object is compiled and linked into the built-in kernel. Because the child Kconfig symbols are booleans, these objects are built-in rather than module objects.

## Dependencies

The Makefile depends on the sibling Kconfig symbols and on kbuild's standard source-to-object naming convention. The common core is expected to provide shared functionality consumed by the SoC-specific objects listed here, while each object corresponds to a specific UniPhier SoC family.

## Integration Points

- Integrates the parent UniPhier pinctrl core object into the build.
- Integrates each per-SoC driver with its Kconfig switch.
- Works with the Kconfig parent dependencies on OF and MFD_SYSCON by building these objects only when the directory is selected by the broader pinctrl build.

## Risks

- `pinctrl-uniphier-core.o` is unconditional within this directory; correct parent-directory gating is needed so it is not built without the required configuration context.
- Adding a new UniPhier SoC requires synchronized changes to Kconfig and this Makefile.
- A typo in an object filename or config symbol would make a selected driver disappear from the build.
- Since all local symbols are booleans, this Makefile does not provide module builds for individual UniPhier SoC drivers.

## Test/Build Signals

Build signals include seeing `pinctrl-uniphier-core.o` compiled when UniPhier pinctrl support is active and seeing each selected SoC object compiled when its `CONFIG_PINCTRL_UNIPHIER_*` symbol is enabled. A configuration enabling all child symbols should compile all listed objects. A minimal configuration with only one child enabled should compile the core plus that one SoC object.
