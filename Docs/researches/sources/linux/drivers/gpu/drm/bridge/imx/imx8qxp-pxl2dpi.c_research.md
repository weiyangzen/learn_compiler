# Research: sources/linux/drivers/gpu/drm/bridge/imx/imx8qxp-pxl2dpi.c

## Purpose

This file implements the i.MX8QXP pixel-link-to-DPI DRM bridge. It selects which pixel-link input feeds the block, converts 36-bit pixel-link RGB formats to 24-bit DPI-style bus formats, and optionally mirrors configuration into a companion PXL2DPI bridge for dual-link LVDS paths.

## Important APIs/Data Structures

- `struct imx8qxp_pxl2dpi` stores the syscon regmap, DRM bridge, optional companion bridge, SCU IPC handle, SC resource, negotiated input/output bus formats, and pixel-link select value.
- `PXL2DPI_CTRL` values encode output mapping, with active paths for `CFG_24BIT` and `CFG2_18BIT`.
- `imx8qxp_pxl2dpi_bridge_funcs` provides attach, destroy, atomic check, mode set, atomic disable, and bus-format negotiation.
- Supported outputs are `MEDIA_BUS_FMT_RGB888_1X24` and `MEDIA_BUS_FMT_RGB666_1X24_CPADHI`; inputs are the matching 36-bit pixel-link RGB formats.

## Control Flow

- Probe allocates the bridge, obtains the parent syscon regmap, gets the SCU IPC handle, reads `fsl,sc-resource`, finds the next bridge from output port 1, parses the input port 0 endpoint ID as `pl_sel`, parses an optional companion, enables runtime PM, and registers the bridge.
- `imx8qxp_pxl2dpi_get_available_ep_from_port()` enforces exactly one available endpoint on a requested port.
- `atomic_check` records the bridge state's selected input and output bus formats in the device struct for use by mode setting and companion mirroring.
- `mode_set` runtime-resumes the block, writes `IMX_SC_C_PXL_LINK_SEL` through SCU, programs `PXL2DPI_CTRL` for 24-bit RGB888 or 18-bit RGB666, and if a companion exists copies bus formats into it and calls the companion's mode-set.
- `atomic_disable` drops the runtime PM reference and forwards disable to the companion when present.

## Dependencies

- Uses i.MX SCU firmware controls, syscon/regmap, runtime PM, OF graph helpers, DRM OF LVDS helpers, and media bus formats.
- Uses DRM bridge atomic helpers and downstream bridge lookup through `of_drm_find_and_get_bridge()`.
- Requires a parent syscon node exposing the PXL2DPI control register.

## Integration Points

- DT graph port 0 selects the pixel-link input by endpoint ID, and port 1 resolves the downstream bridge.
- `fsl,sc-resource` identifies the SCU resource whose pixel-link select control is programmed.
- Optional `fsl,companion-pxl2dpi` enables dual-link pairing, and the driver checks dual-link pixel order by inspecting the downstream bridges' port 1 nodes.
- The bridge commonly connects the i.MX pixel-link path to LDB or panel-facing DPI bridge components.

## Risks

- The available-endpoint helper rejects ports with zero or more than one enabled endpoint, so multi-route DT descriptions must use availability flags carefully.
- Companion validation checks that dual-link order is present but does not store the returned order locally; routing correctness depends on the paired downstream bridge and DT graph.
- Mode-set logs unsupported output formats but does not return an error from the void callback.
- Runtime PM is balanced between `mode_set` and `atomic_disable`, so interrupted or atypical DRM sequencing could affect power references.

## Test/Build Signals

- Build signal is successful compilation as the `fsl,imx8qxp-pxl2dpi` platform driver with SCU and DRM bridge support.
- Probe signal is downstream bridge discovery, pixel-link select parsing from port 0, and optional companion bridge discovery.
- Runtime display tests should verify RGB888 and RGB666 bus-format negotiation, SCU pixel-link select updates, and correct companion behavior in dual-link configurations.
- Failure logs around unavailable endpoints, incompatible companions, or unsupported bus formats are useful bring-up signals.
