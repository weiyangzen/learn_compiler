# Research: sources/linux/drivers/gpu/drm/panel/Makefile

## Purpose
Maps DRM panel Kconfig symbols to the object files compiled into the kernel or panel modules.

## Important APIs/data structures
- Uses kernel build-system `obj-$(CONFIG_SYMBOL) += object.o` entries.
- The listed work-item drivers map as:
  - `CONFIG_DRM_PANEL_ABT_Y030XX067A` to `panel-abt-y030xx067a.o`
  - `CONFIG_DRM_PANEL_ARM_VERSATILE` to `panel-arm-versatile.o`
  - `CONFIG_DRM_PANEL_ASUS_Z00T_TM5P5_NT35596` to `panel-asus-z00t-tm5p5-n35596.o`
  - `CONFIG_DRM_PANEL_AUO_A030JTN01` to `panel-auo-a030jtn01.o`
  - `CONFIG_DRM_PANEL_BOE_BF060Y8M_AJ0` to `panel-boe-bf060y8m-aj0.o`
  - `CONFIG_DRM_PANEL_BOE_HIMAX8279D` to `panel-boe-himax8279d.o`
  - `CONFIG_DRM_PANEL_BOE_TD4320` to `panel-boe-td4320.o`
  - `CONFIG_DRM_PANEL_BOE_TH101MB31UIG002_28A` to `panel-boe-th101mb31ig002-28a.o`
  - `CONFIG_DRM_PANEL_BOE_TV101WUM_LL2` to `panel-boe-tv101wum-ll2.o`

## Control flow
There is no runtime flow. During the kernel build, each enabled `CONFIG_DRM_PANEL_*` symbol causes the corresponding object to be compiled and linked built-in or as a module according to the symbol state.

## Dependencies
Depends on Kbuild and the Kconfig symbols defined in the adjacent `Kconfig`. Each object file in turn depends on the bus, DRM, regulator, GPIO, backlight, or regmap APIs declared by Kconfig.

## Integration points
This file is the build bridge between user-selected panel support and source driver files. Module metadata and OF/SPI/DSI driver registration inside each C file only become reachable when this Makefile includes the object.

## Risks
Typos in symbol names or object names break build inclusion. Kconfig can expose a driver correctly while this Makefile fails to compile it, or stale entries can reference missing files. Ordering is mostly cosmetic but affects readability when comparing Kconfig and Makefile additions.

## Test/build signals
Targeted `M=drivers/gpu/drm/panel` style builds, allmodconfig, and per-symbol module builds validate that each Kconfig entry maps to an existing source file and links with declared dependencies.
