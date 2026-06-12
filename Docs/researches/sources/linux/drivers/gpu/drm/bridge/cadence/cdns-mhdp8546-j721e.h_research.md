# Research: sources/linux/drivers/gpu/drm/bridge/cadence/cdns-mhdp8546-j721e.h

## Purpose

This header declares TI J721E platform hooks and bus flags for the Cadence MHDP8546 core driver.

## Important APIs/Data Structures

- It includes `cdns-mhdp8546-core.h` for shared core types.
- It forward-declares `struct mhdp_platform_ops`.
- It declares `mhdp_ti_j721e_ops` and `mhdp_ti_j721e_bridge_input_bus_flags`.

## Control Flow

- The core driver includes this header under the J721E Kconfig path.
- The OF match table references the exported ops and bus flags through a `struct cdns_mhdp_platform_info`.
- Runtime control then flows through platform `init`, `enable`, and `disable` callbacks.

## Dependencies

- Depends on the core MHDP header and matching implementation file.
- The exported bus flags use DRM bus flag constants from the implementation context.

## Integration Points

- Provides the build-time bridge between optional J721E wrapper support and generic MHDP8546 core logic.
- Keeps the core from needing to know J721E register offsets directly.

## Risks

- Declaration/definition mismatches produce optional-build failures.
- The header exposes only a single platform ops object and static bus flags, so future routing variants would need a richer platform data model.

## Test/Build Signals

- J721E-enabled kernel builds validate both extern declarations.
- Runtime validation comes from core OF match data selecting these symbols for `ti,j721e-mhdp8546`.
