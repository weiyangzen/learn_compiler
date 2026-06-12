# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-sgmii-eth.c

## Purpose
This file implements a Qualcomm DWMAC SGMII PHY driver for Ethernet SERDES operation. It programs QSERDES v5 PLL/TX/RX/PCS registers for 1G SGMII/1000BASE-X and 2.5G 2500BASE-X modes and exposes the PHY to Ethernet MAC consumers through the generic PHY framework.

## Important APIs/Data Structures
- `struct qcom_dwmac_sgmii_phy_data` stores the MMIO regmap, reference clock, and current `phy_interface_t`.
- `qcom_dwmac_sgmii_phy_init_1g()` and `qcom_dwmac_sgmii_phy_init_2p5g()` program mode-specific SERDES and PCS tables.
- `qcom_dwmac_sgmii_phy_calibrate()` selects the table based on `data->interface` and polls readiness/PLL status.
- PHY ops include `power_on`, `power_off`, `set_mode`, `validate`, and `calibrate`.
- `qcom_dwmac_sgmii_phy_regmap_cfg` defines relaxed 32-bit MMIO regmap access with 4-byte stride.

## Control Flow
Probe allocates driver data, maps the register resource, initializes a regmap, creates a generic PHY, obtains the `sgmi_ref` clock, registers the provider, and attaches driver data.

Power-on enables the reference clock and runs calibration. Calibration writes the 1G or 2.5G sequence, then polls `C_READY`, `PCS_READY`, `SGMIIPHY_READY`, and PLL lock bits. `set_mode` validates Ethernet submodes, stores a new interface, and recalibrates immediately if the PHY is already powered. Power-off resets selected PCS bits and disables the clock.

## Dependencies
- Linux PHY framework, Ethernet PHY interface definitions, platform driver, regmap, and clock APIs.
- Qualcomm QMP SGMII, QSERDES v5 COM, and TX/RX register headers.
- Device-tree compatible: `qcom,sa8775p-dwmac-sgmii-phy`.

## Integration Points
- Intended consumer is a DWMAC Ethernet controller that calls generic PHY `set_mode` with `PHY_MODE_ETHERNET` and SGMII/1000BASE-X/2500BASE-X submodes.
- The driver publishes one PHY through `of_phy_simple_xlate`.
- Link speed changes can trigger recalibration while powered.

## Risks
- Register programming is entirely fixed magic values; incorrect interface selection or hardware revision mismatch will likely produce link training failures.
- `set_mode` recalibration while powered assumes the MAC/PCS consumer can tolerate register reprogramming at that point.
- Status polling timeout is broad but still hardware-sensitive; failures only surface as `-ETIMEDOUT`.
- The driver has no reset or regulator handling, so platform firmware/DT must ensure required power domains are already satisfied.

## Test/Build Signals
- Build signal: compile with the Qualcomm Ethernet PHY option and QMP headers available.
- Probe signal: MMIO mapping, regmap creation, `sgmi_ref` clock acquisition, and provider registration should succeed.
- Runtime signal: `phy_set_mode` should accept only `SGMII`, `1000BASEX`, and `2500BASEX`.
- Link signal: readiness and PLL lock polls should pass for both 1G and 2.5G modes, followed by stable Ethernet link.
