# Research: sources/linux/drivers/gpu/drm/panel/panel-ilitek-ili9806e-core.h

## Purpose
This header declares the shared ILI9806E core interface used by the bus-specific DSI and SPI panel drivers. It is the contract between transport files and `panel-ilitek-ili9806e-core.c`.

## Important APIs/data structures
The header declares `ili9806e_get_transport`, `ili9806e_power_off`, `ili9806e_power_on`, `ili9806e_probe`, and `ili9806e_remove`. No structures are exposed; transport-specific drivers receive their own opaque pointer back through `ili9806e_get_transport`.

`ili9806e_probe` takes a `struct device`, transport pointer, `drm_panel_funcs`, and connector type. This is the main abstraction that allows DSI to register a DSI connector and SPI to register a DPI connector while sharing the same core power and panel registration code.

## Control flow
Transport probe allocates its transport state, then calls `ili9806e_probe` with callbacks and connector type. Later panel callbacks call `ili9806e_get_transport` to recover the transport state and `ili9806e_power_on` or `ili9806e_power_off` to sequence shared rails/reset. Transport remove calls `ili9806e_remove`.

## Dependencies
The declarations use `struct drm_panel`, `struct device`, and `struct drm_panel_funcs` types from DRM and driver core headers. The header relies on including translation units to have the needed type declarations available.

## Integration points
This header is included by `panel-ilitek-ili9806e-core.c`, `panel-ilitek-ili9806e-dsi.c`, and `panel-ilitek-ili9806e-spi.c`. It defines the only shared interface among those three listed source files.

## Risks
The transport pointer is untyped, so compile-time checking cannot prevent casting or ownership mistakes in transport files. Because core structs are opaque, new shared state requires API expansion rather than direct access. The header does not include DRM or device headers itself, so include-order assumptions matter.

## Test/build signals
Build signals are successful compilation of the core and both transport files, plus symbol resolution for the exported helpers. Interface regressions will usually show as compile errors in the DSI or SPI transport files.
