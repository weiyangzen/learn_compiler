# Research: sources/linux/drivers/net/ethernet/qualcomm/emac/emac-sgmii-qdf2400.c

## Purpose
This file implements the QDF2400 SGMII v2 initialization sequence for Qualcomm EMAC. It programs PCS and per-lane digital registers, starts the reset lane state machine, waits for lane readiness, disables loopback/BIST state, and masks SGMII interrupts.

## Important APIs/Data Structures
- `int emac_sgmii_init_qdf2400(struct emac_adapter *adpt)` is the SoC-specific initializer used by ACPI revision matching in `emac-sgmii.c`.
- `struct emac_reg_write` and `emac_reg_write_all()` provide table-driven MMIO programming.
- `physical_coding_sublayer_programming` applies PCS power/CDR/TX/equalizer values through `phy->base`.
- `sgmii_laned` applies QDF2400-specific per-lane digital CDR, signal detect, TX margining, band, clock, and receiver settings through `phy->digital`.

## Control Flow
The initializer writes the PCS table, writes the digital lane table, deasserts `EMAC_SGMII_PHY_RESET_CTRL`, starts lane RSM through `SGMII_LN_RSM_START`, then polls `SGMII_PHY_LN_LANE_STATUS` for bit 1. On timeout it logs `"SGMII failed to start"` and returns `-EIO`. On success it clears BIST and CDR loopback controls and masks SGMII interrupts before returning zero.

## Dependencies
The file depends on `emac.h` for adapter/PHY structures and shared SGMII v2 register macros such as `SGMII_LN_RSM_START`, `SGMII_PHY_LN_LANE_STATUS`, and BIST/CDR offsets. It requires both `phy->base` and `phy->digital` to be mapped by `emac_sgmii_config()`.

## Integration Points
`emac-sgmii.c` selects this initializer for ACPI child `QCOM8071` with `_HRV == 2`. It is part of the shared SGMII reset/open/close/link-change operation table under `qdf2400_ops`.

## Risks
The initializer dereferences `phy->digital` without a local NULL check; missing second memory resource in firmware would crash or fault before lane setup. QDF2400 offsets differ from QDF2432, so table reuse across revisions is unsafe. Readiness is determined by one status bit and a fixed poll loop, which can be fragile on slow hardware or clock issues.

## Test/Build Signals
Compile with ACPI-enabled EMAC support to cover the symbol. Runtime validation requires QDF2400 firmware exposing the second SGMII resource and `_HRV == 2`; success is indicated by no `"SGMII failed to start"` error and later EMAC link operation after `emac_sgmii_link_init()`.
