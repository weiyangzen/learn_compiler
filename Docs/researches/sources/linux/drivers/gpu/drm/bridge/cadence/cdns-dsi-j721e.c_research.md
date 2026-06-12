# Research: sources/linux/drivers/gpu/drm/bridge/cadence/cdns-dsi-j721e.c

## Purpose

This file provides TI J721E-specific wrapper operations for the Cadence DSI core. It maps the extra wrapper register block and selects the J721E-supported DPI input routing when the core DSI bridge is enabled.

## Important APIs/Data Structures

- `cdns_dsi_j721e_init()` maps platform resource index 1 into `dsi->j721e_regs`.
- `cdns_dsi_j721e_enable()` writes `DSI_WRAP_DPI_0_EN` to `DSI_WRAP_DPI_CONTROL`.
- `cdns_dsi_j721e_disable()` clears `DSI_WRAP_DPI_CONTROL`.
- `dsi_ti_j721e_ops` is the exported `struct cdns_dsi_platform_ops` consumed by the core OF match data.
- Local macros define the J721E wrapper offsets and routing bits.

## Control Flow

- `cdns_dsi-core.c` selects `dsi_ti_j721e_ops` for compatible `ti,j721e-dsi`.
- Core probe calls `.init`, allowing this wrapper to map the second MMIO resource.
- Core atomic pre-enable calls `.enable` before link/PHY video programming, selecting DPI0 as the active wrapper input.
- Core post-disable calls `.disable`, returning wrapper routing to default.

## Dependencies

- `cdns-dsi-j721e.h` and `cdns-dsi-core.h` define the shared platform ops and `struct cdns_dsi`.
- Linux platform device and MMIO helpers provide resource mapping and `writel`.
- The core driver owns all clock, IRQ, PHY, and MIPI DSI behavior.

## Integration Points

- Device tree must provide a second MMIO resource for the wrapper on `ti,j721e-dsi`.
- The wrapper is integrated through `of_device_get_match_data()` in the core driver.
- The selected route assumes DSS0 DPI2 is wired to DSI DPI0 on J721E.

## Risks

- Missing or misordered platform resources make `.init` fail and block core probe.
- The enable path supports only one fixed J721E routing; alternate DSS/DSI routing is not represented.
- Wrapper disable only clears the DPI control register, so any future wrapper state would need explicit cleanup.

## Test/Build Signals

- Build requires `CONFIG_DRM_CDNS_DSI_J721E` together with the core DSI driver.
- Probe should map resource 1 without `PTR_ERR`.
- A J721E display enable should show the wrapper routing register set before DSI video starts and cleared after disable.
