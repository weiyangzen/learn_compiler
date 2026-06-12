# Research: sources/linux/drivers/staging/fbtft/Kconfig

## Purpose
Declares the staging fbtft menu and per-controller framebuffer driver options for small SPI-connected TFT/OLED/LCD panels.

## Important APIs/Data Structures
`menuconfig FB_TFT` is a tristate gate depending on `FB`, `SPI`, `BACKLIGHT_CLASS_DEVICE`, and `GPIOLIB || COMPILE_TEST`, and selecting framebuffer helper/backlight support. Each `config FB_TFT_*` option enables a specific controller driver.

## Control Flow
When `FB_TFT` is selected, the nested per-panel configs become visible. Individual configs map to object files in `drivers/staging/fbtft/Makefile`.

## Dependencies
Depends on framebuffer, SPI, backlight, GPIO, and kbuild/Kconfig infrastructure.

## Integration Points
Top-level staging Kconfig sources this file. The local Makefile consumes these symbols to build `fbtft.o` plus selected panel modules.

## Risks
Per-panel options mostly lack explicit dependencies beyond the parent gate, so unusual configurations rely on compile-test coverage. One help string names `S6D1211` while the symbol/file target are `S6D1121`.

## Test/Build Signals
A config with `STAGING=y` and `FB_TFT=m/y` should expose the listed controller options and build the selected modules.
