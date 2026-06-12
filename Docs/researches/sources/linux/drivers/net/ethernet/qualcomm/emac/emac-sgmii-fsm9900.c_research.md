# Research: sources/linux/drivers/net/ethernet/qualcomm/emac/emac-sgmii-fsm9900.c

## Purpose
This file provides the FSM9900-specific SGMII/SerDes initialization routine used by the Qualcomm EMAC driver. It programs the internal PCS, QSERDES common, TX, and RX register blocks with fixed bring-up values, starts the SerDes engine, waits for the reset state machine to report ready, and leaves SGMII interrupts masked until the common SGMII code enables them on link-up.

## Important APIs/Data Structures
- `int emac_sgmii_init_fsm9900(struct emac_adapter *adpt)` is the only exported file-local entry point and is selected through `struct sgmii_ops` in `emac-sgmii.c`.
- `struct emac_reg_write` stores one register offset/value pair for bulk programming.
- `emac_reg_write_all()` writes fixed register tables to an MMIO base.
- The important programming tables are `physical_coding_sublayer_programming`, `sysclk_refclk_setting`, `pll_setting`, `cdr_setting`, and `tx_rx_setting`.
- Register and bit macros describe FSM9900 QSERDES tuning, SerDes start, power, PLL, CDR, TX drive, equalization, and interrupt mask fields.

## Control Flow
`emac_sgmii_init_fsm9900()` obtains `adpt->phy.base`, writes each initialization table in order, writes `SERDES_START` to `EMAC_SGMII_PHY_SERDES_START`, then polls `EMAC_QSERDES_COM_RESET_SM` up to `SERDES_START_WAIT_TIMES` with `usleep_range(100, 200)`. If `READY` is not observed, it logs an error on the netdev and returns `-EIO`. On success it masks all SGMII interrupts and returns zero.

## Dependencies
The file depends on `emac.h` for `struct emac_adapter`, `struct emac_sgmii`, shared wrapper register definitions, and Linux MMIO helpers included transitively. It also depends on the common SGMII discovery path to map `phy->base` before this initializer runs.

## Integration Points
`emac-sgmii.c` binds this initializer to devices matching `qcom,fsm9900-emac-sgmii`. `emac_sgmii_config()` calls it during probe, and `emac_sgmii_common_reset()` calls it again after asserting/releasing the wrapper PHY reset. Link autonegotiation setup happens outside this file in common SGMII code.

## Risks
The file contains fixed hardware tuning values; incorrect offsets or bit values can prevent link bring-up or make recovery unreliable. It assumes a single MMIO base contains both PCS and QSERDES offsets. The polling timeout is short and returns a hard probe/reset failure when the ready bit is delayed. Interrupts are blindly masked at the end, so link-error monitoring depends on later common link-change handling.

## Test/Build Signals
Build coverage comes from compiling the EMAC driver with FSM9900 DT support. Runtime signals are successful probe, absence of `"error: ser/des failed to start"`, successful carrier establishment, and SGMII decode-error interrupts being enabled only after link-up by the common path.
