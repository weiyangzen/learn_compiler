# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/dp/dp_config.h

## Purpose

This header centralizes fixed Hibmc DisplayPort configuration constants. It provides bit-depth, symbol, MSA, register offset, reset, clock, sync, interrupt, link-rate, and mode-validation values used by the Hibmc DP implementation.

## Important APIs/Data Structures

- `HIBMC_DP_BPP` sets DisplayPort bits per pixel to 24.
- `HIBMC_DP_SYMBOL_PER_FCLK`, `HIBMC_DP_MSA1`, and `HIBMC_DP_MSA2` provide stream timing/configuration constants.
- `HIBMC_DP_OFFSET`, `HIBMC_DP_HDCP`, `HIBMC_DP_INT_RST`, `HIBMC_DP_DPTX_RST`, `HIBMC_DP_CLK_EN`, and `HIBMC_DP_INT_ENABLE` name fixed hardware configuration values.
- `HIBMC_DP_SYNC_EN_MASK` and `HIBMC_DP_SYNC_DELAY(lanes)` encode sync behavior, with delay depending on whether two lanes are used.
- `HIBMC_DP_LINK_RATE_CAL` and `DP_MODE_VALI_CAL` support link-rate or mode-bandwidth calculations.

## Control Flow

The only control-like construct is `HIBMC_DP_SYNC_DELAY(lanes)`, a macro that selects one of two delay constants based on lane count. All other entries are constant values consumed by implementation code during DP setup and validation.

## Dependencies

This header has no external include dependencies beyond normal preprocessing. Its values are meaningful only with the Hibmc DP hardware register definitions and code paths that program the DP transmitter.

## Integration Points

- DP hardware setup code uses reset, clock, interrupt, HDCP, and offset constants.
- Link and mode validation code can use `HIBMC_DP_BPP`, `HIBMC_DP_LINK_RATE_CAL`, and `DP_MODE_VALI_CAL` to check display bandwidth.
- Sync programming uses `HIBMC_DP_SYNC_DELAY(lanes)` and `HIBMC_DP_SYNC_EN_MASK` with lane configuration from shared DP state.

## Risks

- These are hardware-specific magic values. Changing them without hardware documentation can break DP transmitter reset, clocking, sync, or mode validation.
- `HIBMC_DP_SYNC_DELAY(lanes)` only distinguishes exactly two lanes from all other counts; support for new lane counts would need a more explicit mapping.
- `DP_MODE_VALI_CAL` embeds an 80 percent calculation in a constant, so changes to link-rate policy require updating both the value and its rationale.

## Test/Build Signals

- Build signal: Hibmc DP files compile when these constants are included.
- Runtime signal: DP modes validate at expected bandwidths, transmitter reset/clock enable succeeds, and link sync timing works for one-lane and two-lane configurations.
