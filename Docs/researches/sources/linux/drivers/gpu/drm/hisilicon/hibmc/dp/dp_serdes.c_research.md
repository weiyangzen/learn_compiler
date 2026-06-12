# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/dp/dp_serdes.c

## Purpose
- Programs the DP SerDes lane rate and TX swing/pre-emphasis settings used by hibmc link training.
- Initializes the SerDes block to a default HBR3, voltage-swing-level-0 state.

## Important APIs/Data Structures
- `hibmc_dp_serdes_set_tx_cfg()` maps DP training lane settings to PMA de-emphasis register values and writes both lanes.
- `hibmc_dp_serdes_rate_switch()` writes the per-lane SerDes bandwidth selectors and verifies completion.
- `hibmc_dp_serdes_init()` derives `serdes_base` from the DP base, initializes both lane PMA registers, and switches to HBR3.
- The internal `serdes_tx_cfg[4][4]` table encodes supported voltage swing and pre-emphasis combinations.

## Control Flow
- TX configuration iterates over `HIBMC_DP_LANE_NUM_MAX`, extracts voltage swing and pre-emphasis fields from each lane train byte, writes PMA settings, waits 300-500 us, and requires the lane status register to equal `DP_SERDES_DONE`.
- Rate switching writes lane 0 and lane 1 rate registers, waits, checks the same done status, and logs downgraded rates.
- Initialization sets `dp->serdes_base`, seeds both lanes with level-0/pre-0 values, and calls the rate switch helper.

## Dependencies
- Depends on DP training bit masks, local DP config constants, `FIELD_GET()` / `FIELD_PREP()`, MMIO accessors, and delay helpers.
- Called by `dp_hw.c` at hardware init and by `dp_link.c` during link-rate changes and train-set updates.

## Integration Points
- Converts sink-requested voltage/pre-emphasis changes from the DP link-training state machine into hardware SerDes writes.
- The completion status read is a critical synchronization point before DPCD training-set updates can be considered effective.

## Risks
- The TX table has unsupported entries represented as zero; out-of-range or unsupported sink adjust requests return `-EINVAL`.
- The function always programs the maximum lane count, so hardware/register layout must match two lanes even when the active link is one lane.
- SerDes completion checks are binary and timing-sensitive; transient status failures return `-EAGAIN` and can abort or downgrade training.

## Test/Build Signals
- Build verifies the local DP symbols and bitfield helpers line up.
- Runtime validation is visible through link-training success, downgrade logs, and `dp serdes cfg/rate switching failed` debug messages.
