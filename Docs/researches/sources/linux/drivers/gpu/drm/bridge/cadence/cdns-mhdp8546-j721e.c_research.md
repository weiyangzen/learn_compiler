# Research: sources/linux/drivers/gpu/drm/bridge/cadence/cdns-mhdp8546-j721e.c

## Purpose

This file provides TI J721E wrapper support for the Cadence MHDP8546 DisplayPort bridge. It maps a J721E-specific register block, selects the fixed VIF/DPI route used for SST output, and exports input bus flags needed by the core bridge atomic check.

## Important APIs/Data Structures

- `cdns_mhdp_j721e_init()` maps platform resource index 1 into `mhdp->j721e_regs`.
- `cdns_mhdp_j721e_enable()` enables VIF0 and selects DPI2 through `DPTX_SRC_CFG`.
- `cdns_mhdp_j721e_disable()` clears wrapper state through `DPTX_DSC_CFG`.
- `mhdp_ti_j721e_ops` exports the platform operation table.
- `mhdp_ti_j721e_bridge_input_bus_flags` exports static DRM bus flags: pixel data/sample on negative edge and data-enable high.

## Control Flow

- The core OF match table uses this file's data for `ti,j721e-mhdp8546`.
- During core probe, platform `.init` maps the wrapper registers.
- During atomic enable, the core calls `.enable` before programming the VIF clock and video stream.
- During atomic disable, the core calls `.disable` after VIF shutdown.
- During atomic check, the core copies the exported input bus flags into bridge state.

## Dependencies

- `cdns-mhdp8546-j721e.h` and the core MHDP header provide types and extern declarations.
- Linux platform device and MMIO helpers provide resource mapping and register writes.
- The core driver owns firmware loading, link training, DP AUX, bridge operations, and HPD.

## Integration Points

- Device tree must provide a second MMIO resource for the J721E wrapper.
- The wrapper hardcodes the J721E SST route where DSS0 DPI0 connects to eDP DPI2 and then to VIF0.
- The bus flags define the timing contract between the upstream display controller and MHDP input.

## Risks

- Only the fixed VIF0/DPI2 route is supported; alternate J721E topologies would need new selection logic.
- Disable writes `DPTX_DSC_CFG` rather than the source config register used in enable, so wrapper reset behavior depends on hardware defaults and may deserve verification.
- A missing resource 1 blocks the whole core probe for this compatible.

## Test/Build Signals

- Build requires `CONFIG_DRM_CDNS_MHDP8546_J721E`.
- Probe should successfully map the wrapper resource.
- Atomic check should expose the expected bus flags, and an enable trace should show VIF0 selected before DP stream enable.
