# Research: sources/linux/drivers/reset/amlogic/Kconfig

## Purpose
This Kconfig file defines Amlogic Meson reset-controller options. It separates reusable Meson reset core code from MMIO platform, auxiliary-bus, and audio-arbiter provider drivers.

## Important APIs/data structures
Key symbols are `RESET_MESON_COMMON`, `RESET_MESON`, `RESET_MESON_AUX`, and `RESET_MESON_AUDIO_ARB`. `RESET_MESON_COMMON` selects `REGMAP`; `RESET_MESON` selects `REGMAP_MMIO` and the common module; `RESET_MESON_AUX` selects `AUXILIARY_BUS` and the common module.

## Control flow
The common symbol is hidden and selected by concrete drivers. User-visible options appear for the platform Meson controller, auxiliary Meson controller, and audio memory arbiter controller, with visibility tied to `ARCH_MESON` or `COMPILE_TEST`.

## Dependencies
The file depends on architecture symbol `ARCH_MESON` for normal platform builds and `COMPILE_TEST` for broader build coverage. The common driver depends on regmap infrastructure.

## Integration points
Symbols are consumed by `drivers/reset/amlogic/Makefile`. The common module exports the shared `meson_reset_controller_register()` helper used by the platform and auxiliary drivers.

## Risks
If `RESET_MESON_COMMON` is not selected with a consumer, the Meson platform and auxiliary drivers will miss their shared registration and operation definitions. Auxiliary support also depends on the parent device providing a regmap.

## Test/build signals
Build coverage comes from enabling each symbol. `RESET_MESON` should build `reset-meson.o` and `reset-meson-common.o`; `RESET_MESON_AUX` should build `reset-meson-aux.o` and common code.
