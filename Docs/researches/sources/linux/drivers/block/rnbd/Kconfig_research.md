# Research: sources/linux/drivers/block/rnbd/Kconfig

## Purpose
Declares the RNBD kernel configuration options for the RDMA Network Block Device subsystem, separating common enablement from the client and server roles and wiring each role to its RTRS transport dependency.

## Important APIs/Data Structures
- `config BLK_DEV_RNBD`: internal common boolean selected by both client and server variants.
- `config BLK_DEV_RNBD_CLIENT`: tristate option for the RNBD client.
- `config BLK_DEV_RNBD_SERVER`: tristate option for the RNBD server.
- Dependency edges:
  - client depends on `INFINIBAND_RTRS_CLIENT`
  - server depends on `INFINIBAND_RTRS_SERVER`
- Select edges:
  - both roles select `BLK_DEV_RNBD`
  - client additionally selects `SG_POOL`

## Control Flow
There is no runtime control flow. Kconfig evaluation determines whether the RNBD client and server objects are available to the build, whether they can be built as modules, and whether prerequisite RTRS transport support is present. The common `BLK_DEV_RNBD` symbol acts as a hidden umbrella selected by the role-specific options.

## Dependencies
- Kconfig language and symbol resolution.
- RTRS transport support through `INFINIBAND_RTRS_CLIENT` and `INFINIBAND_RTRS_SERVER`.
- Scatter-gather pool infrastructure via the client’s `select SG_POOL`.

## Integration Points
- Controls whether the RNBD client/server objects listed in the local `Makefile` participate in the kernel build.
- Establishes that RNBD is not standalone RDMA code; it is layered on top of the RTRS transport stack.
- The help text is the primary user-facing integration point for kernel configurators choosing between exporting local block devices and mapping remote ones.

## Risks
- `select BLK_DEV_RNBD` hides the common symbol from direct user intent, so troubleshooting missing RNBD code requires understanding the role-specific options.
- Mis-specified dependency symbols would not fail at runtime; they would silently make the options unavailable or produce incomplete builds.
- The client and server can be enabled independently, so integration testing needs to cover split-role configurations as well as both-enabled builds.

## Test/Build Signals
- `make menuconfig` / `nconfig` visibility is the immediate signal: the client and server options should only appear when the matching RTRS dependency is enabled.
- Kernel build artifacts should include `rnbd-client` and/or `rnbd-server` only when their symbols resolve truthy.
- Kconfig linting or allmodconfig-style builds are the main safety net for dependency regressions in this file.
