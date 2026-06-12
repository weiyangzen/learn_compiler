# Research: sources/linux/drivers/gpu/drm/msm/dsi/dsi_cfg.h

## Purpose

`dsi_cfg.h` defines MSM DSI hardware version constants and the configuration/operation structures used to specialize the generic DSI host driver for many Qualcomm controller revisions and SoCs.

## Important APIs/Data Structures

- Version constants identify DSI v2 and many DSI 6G minor revisions from v1.0 through v2.10.0.
- `DSI_6G_REG_SHIFT` describes the register offset shift for 6G controllers.
- `VARIANTS_MAX` bounds alternate base-address rows for matching similar hardware revisions.
- `struct msm_dsi_config` stores IO offset, regulator table, bus clock names/counts, and controller base address variants.
- `struct msm_dsi_host_cfg_ops` stores version-specific function pointers for link clocks, clock initialization, TX buffer allocation/access, DMA base lookup, and clock-rate calculation.
- `struct msm_dsi_cfg_handler` binds hardware major/minor revision to config and ops.
- `msm_dsi_cfg_get()` resolves a handler.

## Control Flow

After `dsi_host.c` reads the hardware revision, it calls `msm_dsi_cfg_get()`. The resulting handler controls initialization, power, clock, command-buffer, and rate-calculation control flow for the lifetime of that host. Each host path calls through `cfg_hnd->ops` instead of branching on hardware versions directly.

## Dependencies

The header includes `dsi.h` for `struct msm_dsi_host` forward-use in callback prototypes and host-related types. It also relies on Linux regulator and resource-size types through included DSI headers and implementation context.

## Integration Points

- Implemented by `dsi_cfg.c`.
- Consumed by `dsi_host.c` during version detection, id detection, regulator/clock acquisition, runtime power, command transfer, and PHY clock request calculation.
- Operation table callbacks are implemented in `dsi_host.c`, tying the config header to concrete host routines.

## Risks

- The operation table is a hardware abstraction boundary; missing callbacks are valid for some generations but must be checked before use where optional.
- Version constants must match hardware register encodings exactly.
- `io_start` variant matching assumes DT resources use expected physical base addresses.
- Changing `VARIANTS_MAX` or `DSI_MAX` affects table layout and id detection loops.

## Test/Build Signals

- Compilation verifies operation-table callback signatures and structure field usage.
- Runtime validation is successful config lookup for each supported major/minor revision.
- Host bring-up should be tested on at least one DSI v2, one older 6G, one 6G v2, and one v2.9+ target because their operation tables differ.
