# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-aon-v8.h

## Purpose

This header maps the always-on PCS register block for QMP V8 PHYs. The offsets cover separate USB3, USB4, and DisplayPort AON clamp or toggle controls plus a dummy status register.

## Important APIs/Data Structures

The exported macros are `QPHY_V8_PCS_AON_USB3_AON_CLAMP_ENABLE`, `QPHY_V8_PCS_AON_USB4_AON_CLAMP_ENABLE`, `QPHY_V8_PCS_AON_USB3_AON_TOGGLE_ENABLE`, `QPHY_V8_PCS_AON_USB4_AON_TOGGLE_ENABLE`, `QPHY_V8_PCS_AON_DP_AON_TOGGLE_ENABLE`, and `QPHY_V8_PCS_AON_DUMMY_STATUS`. They are offsets from `0x00` through `0x14` in four-byte steps.

## Control Flow

There is no code path in the header. A consumer chooses the relevant protocol-specific macro and performs MMIO access as part of its own PHY startup, low-power, or mode-switching sequence.

## Dependencies

The header is self-contained apart from its include guard. It assumes another source file owns register mapping, synchronization, and the values written to the AON registers.

## Integration Points

The macros integrate with V8 multi-protocol QMP PHY drivers that have AON controls outside the protocol PCS region. The split USB3, USB4, and DP names indicate that this block can coordinate shared or alternate-mode PHY behavior.

## Risks

The V8 AON block has protocol-specific controls with adjacent offsets, so copy/paste mistakes can toggle the wrong protocol path. The dummy status name also suggests that not every status-looking register is a functional readiness signal.

## Test/Build Signals

Compile-time use should catch misspelled macro names. Runtime validation belongs to the including driver: USB3, USB4, and DP clamp or toggle changes should affect only the intended AON path and preserve normal PCS programming.
