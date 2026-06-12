# Research: sources/linux/drivers/media/platform/qcom/camss/camss-csiphy-2ph-1-0.c

## Purpose

This file implements Qualcomm CAMSS CSIPHY hardware operations for the two-phase version 1.0 PHY. It calculates lane masks and settle counts, programs D-PHY lane registers, handles PHY reset/interrupts, and exports `csiphy_ops_2ph_1_0`.

## Important APIs/Data Structures

- Register macros cover per-lane config registers, global reset/power/IRQ command, hardware version, interrupt status/mask/clear, init timing, and wakeup timing.
- `csiphy_get_lane_mask()` builds a bitmask from clock and data lane positions.
- `csiphy_hw_version_read()` reads and logs the PHY hardware version.
- `csiphy_settle_cnt_calc()` derives HS settle count from link frequency and timer clock.
- `csiphy_lanes_enable()` and `csiphy_lanes_disable()` program lane configuration and global power/reset state.
- `csiphy_ops_2ph_1_0` supplies init, reset, version read, lane enable/disable, and ISR callbacks.

## Control Flow

- Init performs PHY reset and version read.
- Lane enable calculates the settle count, resets the block, powers lanes, writes timing registers, configures clock and data lanes, unmasks interrupts, and releases the PHY into active state.
- Lane disable masks/clears interrupts, disables lane configuration, and powers down/reset the PHY.
- ISR reads each interrupt status register, clears observed bits, triggers global IRQ clear command, and returns `IRQ_HANDLED`.

## Dependencies

- Depends on CAMSS CSIPHY shared structures from included CAMSS headers.
- Uses MMIO access, IRQ APIs, and timing calculations based on link frequency and timer clock rate supplied by common CSIPHY code.

## Integration Points

- The common CAMSS CSIPHY driver selects `csiphy_ops_2ph_1_0` for matching hardware resources.
- CSID link setup reads CSIPHY lane configuration after a sensor link is active, so this PHY programming must agree with CSID lane assignment.
- Interrupt status is used mainly for diagnostics and error visibility during CSI-2 reception.

## Risks

- Settle-count calculation is sensitive to link frequency and timer clock accuracy; wrong values can cause intermittent CSI-2 capture failures.
- Lane positions must be valid and match device-tree endpoint configuration.
- Interrupt masks are broad; failing to clear all pending status can cause repeated IRQs.

## Test/Build Signals

- Build should resolve `csiphy_ops_2ph_1_0` inside the CAMSS aggregate.
- Runtime tests should cover version read, lane enable/disable for 1-4 data lanes, invalid/missing link frequencies, IRQ clearing, and stream bring-up through a connected CSID.
