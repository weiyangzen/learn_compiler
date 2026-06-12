# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v8.h

## Purpose

This header defines QMP V8 DisplayPort PHY offsets, including newer AUX-less timing and lane-drive controls in addition to VCO, lane control, AUX status, and PHY status registers.

## Important APIs/Data Structures

- `QSERDES_V8_DP_PHY_VCO_DIV` controls the V8 VCO divider.
- `QSERDES_V8_DP_PHY_TSYNC_OVRD`, `AUXLESS_CFG1`, `LFPS_PERIOD`, `LFPS_CYC`, `AUXLESS_SETUP_CYC`, and `AUXLESS_SILENCE_CYC` support V8-specific timing setup.
- `QSERDES_V8_DP_PHY_TX0_TX1_LANE_CTL` and `TX2_TX3_LANE_CTL` control lane groups.
- `QSERDES_V8_DP_PHY_LN0_DRV_LVL` and `LN1_DRV_LVL` configure lane drive levels.
- `QSERDES_V8_DP_PHY_STATUS` is the V8 status register.

## Control Flow

- The header has no functions.
- `qmp_v8_configure_dp_clocks()` and `qmp_v8_configure_dp_phy()` in the combo driver write several of these offsets while configuring DP link clocks and enabling the PHY.

## Dependencies

- Consumers provide the DP PHY MMIO base, field values, and sequencing.
- Common DP register definitions and AUX error masks are defined outside this V8-specific header.

## Integration Points

- The listed combo driver uses these constants for the `glymur` V8/N3 USB43DP configuration path.
- The offsets are part of the V8 register-layout and callback contract for DP link-rate setup, lane enable, AUX-less setup, and readiness polling.

## Risks

- `QSERDES_V8_DP_PHY_AUXLESS_SETUP_CYC` and `QSERDES_V8_DP_PHY_AUXLESS_SILENCE_CYC` are both defined as `0x0d8`, which may be intentional aliasing or a register-definition hazard requiring hardware confirmation.
- V8 adds controls not present in earlier headers; missing one write can break DP bring-up even if shared V4/V6 logic appears similar.
- The header does not document bit meanings for the V8-only registers.

## Test/Build Signals

- Build signal is successful use by V8 combo PHY code.
- Runtime validation should include V8 DP link training, clock-rate changes, and absence of PHY status timeouts.
- AUX-less and LFPS timing writes should be checked during hardware bring-up if DP fails only on V8/N3 variants.
