# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-usb43-qserdes-com-v8.h

## Purpose

This header defines register offsets for the Qualcomm QMP USB4/USB3 QSERDES common v8 block. It covers PLL, spread-spectrum clocking, clock selection, VCO tuning, calibration, adaptive analog control, status, debug, and miscellaneous common-block registers used by USB4/3 PHY initialization code.

## Important APIs/Data Structures

- The file exposes preprocessor offset macros only; it has no functions, structs, enums, or storage.
- The include guard is `QCOM_PHY_QMP_USB43_QSERDES_COM_V8_H_`.
- Mode-specific PLL programming groups are defined for mode 0, mode 1, and mode 2, including SSC step size, clock divider, charge pump, PLL R/C controls, lock compare, fractional divider, loop gain, VCO tune, and IVCO fields.
- Common control offsets include `QSERDES_V8_USB43_COM_BG_TIMER`, `SSC_EN_CENTER`, `POST_DIV`, `BIAS_EN_CLKBUFLR_EN`, `SYS_CLK_CTRL`, `SYSCLK_BUF_ENABLE`, `PLL_EN`, `PLL_CNTRL`, `SYSCLK_EN_SEL`, `RESETSM_CNTRL`, and `LOCK_CMP_EN`.
- Calibration and tuning offsets include VCO tune min/max/timers, BIN VCO calibration compare fields, IVCO calibration fields, adaptive analog controls, DCC/LDO calibration fields, and PSM calibration enable.
- Status/debug offsets include mode-operation status, sysclk-detect status, common status, reset-state status, calibration-code status registers, debug buses, and `C_READY_STATUS`.

## Control Flow

- There is no runtime control flow in this header.
- Consumer drivers include it, place these offsets in QMP init tables, and rely on shared table walkers to issue MMIO writes in the required hardware sequence.
- Runtime reads of status/debug offsets are possible in consumers, but this header itself only names the addresses.

## Dependencies

- The header depends only on the preprocessor and the GPL-licensed kernel source context.
- It is designed for Qualcomm QMP PHY drivers that already provide mapped SERDES common bases and register-write helpers.
- The register map must match the USB4/USB3 QSERDES COM v8 hardware block; older `QSERDES_V8_COM_*` or USB3-only naming may not be interchangeable.

## Integration Points

- QMP USB4/3 PHY init tables can reference these macros through `QMP_PHY_INIT_CFG()` entries for SERDES common programming.
- The header complements `phy-qcom-qmp-usb43-pcs-v8.h` by covering the SERDES common block while that file covers PCS offsets.
- Device Tree integration is indirect: an OF compatible selects a driver config whose register tables reference these macros.

## Risks

- The large number of sequential offsets makes copy/paste or mode-suffix mistakes easy; such errors usually compile but misprogram PLL or calibration registers.
- Mode 0/1/2 groups are similar but not identical. Reusing the wrong mode register can affect rate switching, lock detection, or calibration.
- This file has no local tests or assertions to verify spacing, so validation depends on downstream driver build coverage and hardware bring-up.

## Test/Build Signals

- Build signal: any driver table using these macros should compile without unresolved identifiers after including the header.
- Runtime signal: successful PLL lock, ready/status bits, and PHY link training in the consuming driver indicate the offsets match the hardware.
- Failure signal: PHY initialization timeouts, PLL lock failures, or debug/status reads that never transition can indicate wrong offset usage or an incompatible register map.
