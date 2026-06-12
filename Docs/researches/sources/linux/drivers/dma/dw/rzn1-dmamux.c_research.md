# Research: sources/linux/drivers/dma/dw/rzn1-dmamux.c

## Purpose
This file implements a Renesas RZ/N1 DMAMUX router that sits in front of one of two DMA masters. Its job is not to move data directly, but to translate OF DMA specifiers into a selected master controller plus a configured mux line, and to undo that routing when the client releases the channel.

## Important APIs/Data Structures
- `struct rzn1_dmamux_data` stores the exported `dma_router` plus a bitmap tracking which mux request lines are in use.
- `struct rzn1_dmamux_map` stores the allocated mux request index so it can be released later.
- `rzn1_dmamux_route_allocate()` is the core routing callback registered with `of_dma_router_register()`.
- `rzn1_dmamux_free()` is the release callback that clears the bitmap and frees the route record.
- `rzn1_dmamux_probe()` validates the referenced DMA master and registers the router.

## Control Flow
At probe time the driver allocates `rzn1_dmamux_data`, verifies that the first `dma-masters` phandle points at a supported `"renesas,rzn1-dma"` controller, stores private data on the platform device, and registers an OF DMA router.

During client allocation, `rzn1_dmamux_route_allocate()`:
1. Validates that the DMA specifier has six cells.
2. Extracts the client channel, target mux request line, and mux value from the specifier.
3. Validates channel-to-request-line alignment and selects DMA master 0 or 1 based on the request index.
4. Rewrites `dma_spec->np` to point at the chosen DMA master and shortens `args_count` by two so the downstream DMA controller sees only its own cells.
5. Claims the mux line in `used_chans` and programs the SoC system controller through `r9a06g032_sysctrl_set_dmamux()`.
6. Returns a small route-allocation cookie for later cleanup.

When the client releases the route, `rzn1_dmamux_free()` clears the claimed bit and frees the map object.

## Dependencies
- OF DMA router infrastructure from `<linux/of_dma.h>`.
- Platform-device and OF helpers from `<linux/platform_device.h>`, `<linux/of.h>`, and `<linux/of_platform.h>`.
- Renesas sysctrl programming API from `<linux/soc/renesas/r9a06g032-sysctrl.h>`.
- Dynamic allocation and bitmap helpers from `<linux/slab.h>` and `<linux/bitops.h>`.

## Integration Points
- Integrates above the real `"renesas,rzn1-dma"` DMA controller by rewriting the target phandle in the client’s DMA specifier.
- Integrates with the SoC sysctrl block through `r9a06g032_sysctrl_set_dmamux()` to physically program mux routing.
- Exposes itself to DT-based clients via compatible string `"renesas,rzn1-dmamux"`.

## Risks
- The route-allocation path mutates the incoming `of_phandle_args`; downstream assumptions about original cell count would be invalid.
- A bad DT encoding can silently misroute requests if the six-cell contract is misunderstood by board code.
- Route exclusivity is enforced only by the local bitmap, so external sysctrl modifications could desynchronize software state from hardware state.

## Test/Build Signals
- Build signals include successful resolution of `dma_router`, OF DMA APIs, and the Renesas sysctrl symbol.
- Runtime signals are probe success, successful DMA channel requests from DT clients, `-EBUSY` on duplicate mux-line allocation, and correct teardown through `route_free`.
