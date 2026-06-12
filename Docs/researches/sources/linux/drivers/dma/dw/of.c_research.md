# Research: sources/linux/drivers/dma/dw/of.c

## Purpose
- Implements device-tree parsing and OF DMA controller registration for DesignWare DMAC devices.
- Translates firmware DMA specifiers into `dw_dma_slave` filter arguments understood by the common DW DMAC core.

## Important APIs/Data Structures
- `dw_dma_of_xlate()` interprets OF phandle arguments into source/destination request IDs, memory/peripheral master indices, and an optional channel bitmask.
- `dw_dma_parse_dt()` allocates and fills `struct dw_dma_platform_data` from DT properties such as channel count, master count, block size, widths, multi-block flags, max burst, and protection control.
- `dw_dma_of_controller_register()` and `dw_dma_of_controller_free()` manage the OF DMA controller registration lifecycle.

## Control Flow
- Platform probe may call `dw_dma_parse_dt()` when no static platform data is supplied; parsing validates counts and optional arrays before returning the populated platform data.
- After the DMA Engine device is registered, `dw_dma_of_controller_register()` exposes the controller to OF DMA clients.
- Client lookups invoke `dw_dma_of_xlate()`, which validates argument ranges and then requests a matching slave channel through `dma_request_channel()` and `dw_dma_filter()`.

## Dependencies
- Depends on OF core APIs, OF DMA helpers, the DW DMAC common filter function, and the public platform-data structure from `<linux/dma/dw.h>`.
- Uses `devm_kzalloc()` and property-reading helpers from the platform device context.

## Integration Points
- Called by the platform wrapper in `platform.c` for DT-described DW DMAC devices.
- Connects device-tree DMA consumers to the generic DMA Engine channels registered by the shared core.

## Risks
- Argument interpretation is positional and lightly encoded, so DT binding mismatches will surface as failed channel lookup rather than obvious runtime faults.
- Parsing still accepts a deprecated `data_width` property while preferring `data-width`, which helps compatibility but adds maintenance complexity.
- The optional `channels` argument is a bitmask and must remain aligned with `dw_dma_filter()` expectations.

## Test/Build Signals
- Build success under `CONFIG_OF` is the main build signal.
- Runtime validation includes successful `of_dma_controller_register()` calls and correct channel acquisition by DT clients.
- Good regressions cover deprecated versus current width properties, optional channel masks, and bounds checking on specifier arguments.
