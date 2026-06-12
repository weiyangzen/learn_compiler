# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-dp-qserdes-com-v8.h

## Purpose

This header defines the QSERDES COM register offsets for QMP V8 DisplayPort PHYs. It provides the V8 PLL, spread-spectrum clocking, lock comparator, VCO tune, system clock, bias, and common-status register namespace used by V8 DP initialization tables.

## Important APIs/Data Structures

- PLL and clock-selection offsets include `DP_QSERDES_V8_COM_HSCLK_SEL_1`, `CLK_SELECT`, `CORECLK_DIV_MODE0`, `CORE_CLK_EN`, and `SVS_MODE_CLK_SEL`.
- SSC and fractional divider offsets include `SSC_STEP_SIZE*`, `SSC_PER*`, `SSC_ADJ_PER1`, `DEC_START_MODE0`, and `DIV_FRAC_START*_MODE0`.
- PLL loop/tuning offsets include `CP_CTRL_MODE0`, `PLL_RCTRL_MODE0`, `PLL_CCTRL_MODE0`, `INTEGLOOP_GAIN*`, `VCO_TUNE*`, `VCO_TUNE_CTRL`, and `VCO_TUNE_MAP`.
- Status offsets include `DP_QSERDES_V8_COM_CMN_STATUS` and `DP_QSERDES_V8_COM_C_READY_STATUS`.

## Control Flow

- The header has no functions.
- V8 DP SERDES init tables in the combo driver reference these offsets before DP link-rate-specific tables are applied and readiness is polled.

## Dependencies

- It depends on consuming QMP code to provide `struct qmp_phy_init_tbl` entries and the DP SERDES MMIO base.
- Common table-writing helpers come from `phy-qcom-qmp-common.h`.

## Integration Points

- `phy-qcom-qmp-combo.c` uses this namespace for the `qmp_v8_dp_serdes_tbl` and V8 link-rate tables.
- The status offsets connect SERDES programming to common-ready polling in DP PHY bring-up.
- These definitions complement `phy-qcom-qmp-dp-phy-v8.h`, which covers the DP PHY block rather than the QSERDES COM block.

## Risks

- PLL table offsets are dense and hardware-specific; a single wrong offset can prevent lock or generate incorrect link clocks.
- Some offsets are not sorted numerically in declaration order, so readers should not infer sequence from the header.
- The header does not include field masks or valid values; all semantic correctness is in the tables.

## Test/Build Signals

- Build signal is successful reference of V8 COM constants from DP SERDES tables.
- Runtime signal is successful SERDES common-ready polling and DP link clock operation on V8 hardware.
- Link-rate testing at RBR/HBR/HBR2/HBR3 exercises different subsets of these PLL definitions.
