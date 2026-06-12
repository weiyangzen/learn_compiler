# Research: sources/linux/drivers/gpu/drm/sti/sti_gdp.c

## Purpose
`sti_gdp.c` implements STi GDP graphics planes. It validates framebuffer updates, builds DMA-resident top/bottom GDP node lists, posts those nodes to hardware through the NVN register, handles VTG field callbacks, and exposes GDP register/node debugfs dumps.

## Important APIs/Data Structures
`struct sti_gdp` embeds `struct sti_plane` and stores registers, GDP pixel clock, main/aux clock parents, VTG notifier, current-field state, two banks of `struct sti_gdp_node_list`, and registered VTG. `struct sti_gdp_node` mirrors hardware node registers. Public API is `sti_gdp_create()`. Helpers include `sti_gdp_fourcc2format()`, `sti_gdp_get_free_nodes()`, `sti_gdp_get_current_nodes()`, and `sti_gdp_disable()`.

## Control Flow
Creation allocates the plane, initializes DMA nodes and optional GDP clocks, registers a DRM universal plane, and installs helper funcs/properties. Atomic check validates format, DMA GEM object, dimensions, and GDP clock rate/parent. Atomic update skips unchanged state, registers for VTG and enables the pixel clock on first use, chooses a free node bank, fills top and bottom nodes with format, alpha range, address, pitch, size, and VTG-derived viewport coordinates, handles interlaced bottom-field address adjustment, and writes/patches NVN for synchronized display. Disable marks the plane disabling; CRTC flush moves it to flushing; VTG callback calls `sti_gdp_disable()` on the next field.

## Dependencies
The file depends on DRM atomic/FB/GEM DMA helpers, DMA allocation, Linux clock/OF APIs, compositor VTG lookup, and common STi plane/VTG helpers.

## Integration Points
`sti_compositor.c` creates GDP planes for primary and overlay use. `sti_crtc_atomic_flush()` enables/disables mixer layers and z-order after GDP updates. VTG callbacks synchronize field state and delayed disable.

## Risks
GDP scaling is not supported; larger destinations are clamped and smaller destinations cropped. Node memory allocation failure only logs in init and can leave later node users invalid. Clock pointers may be error values if optional clock acquisition failed, yet later code tests mainly for non-null.

## Test/Build Signals
Runtime signals include supported format acceptance, debugfs `gdpN` and `gdpN_node` dumps, correct NVN changes across progressive/interlaced modes, absence of underflow bits, and synchronized disable on the next VTG event.
