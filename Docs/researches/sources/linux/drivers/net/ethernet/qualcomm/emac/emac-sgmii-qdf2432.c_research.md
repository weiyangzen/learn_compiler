# Research: sources/linux/drivers/net/ethernet/qualcomm/emac/emac-sgmii-qdf2432.c

## Purpose
This file contains the QDF2432 SGMII v2 bring-up sequence for Qualcomm EMAC. It configures PCS and digital lane registers, starts the lane reset state machine, validates lane readiness, disables loopback/BIST, and leaves interrupt enabling to common SGMII code.

## Important APIs/Data Structures
- `int emac_sgmii_init_qdf2432(struct emac_adapter *adpt)` is the QDF2432 initializer used for DT and ACPI matches.
- `struct emac_reg_write` plus `emac_reg_write_all()` implement table-driven register writes.
- `sgmii_laned` is the QDF2432-specific digital lane tuning table.
- `physical_coding_sublayer_programming` programs PCS power-down, CDR, TX power, and lane equalization registers.

## Control Flow
The function writes the PCS and lane tables, clears `EMAC_SGMII_PHY_RESET_CTRL`, writes `1` to `SGMII_LN_RSM_START`, and polls `SGMII_PHY_LN_LANE_STATUS` until bit 1 is set or the wait loop expires. Timeout returns `-EIO`. Success clears digital/SERDES loopback registers and masks all SGMII interrupts.

## Dependencies
It includes `emac.h`, relying on shared adapter/SGMII structures and common SGMII v2 register definitions. Like QDF2400, it requires `phy->digital` to be mapped from the second platform memory resource.

## Integration Points
`emac-sgmii.c` assigns this initializer to DT compatible `qcom,qdf2432-emac-sgmii` and to ACPI `QCOM8071` with missing `_HRV` or `_HRV == 1`. The common SGMII operation table handles open, close, link-change interrupt enablement, and reset around this init function.

## Risks
The QDF2432 table is similar but not identical to QDF2400; small offset/value changes are hardware-sensitive. There is no defensive check for `phy->digital`. If the lane ready bit does not assert within the fixed retry window, probe or reset fails. Clearing BIST/CDR loopback assumes these shared offsets are valid for the mapped PCS block.

## Test/Build Signals
Build with EMAC and either DT or ACPI QDF2432 support. Runtime signals include successful probe, no `"SGMII failed to start"` messages, and stable link after common autonegotiation setup. ACPI tables without `_HRV` should still select this path.
