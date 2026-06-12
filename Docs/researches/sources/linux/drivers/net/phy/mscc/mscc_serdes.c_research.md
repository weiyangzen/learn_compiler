# Research: sources/linux/drivers/net/phy/mscc/mscc_serdes.c

## Purpose

This file implements the 6G SerDes configuration sequence used by VSC85xx package PHYs. It performs LCPLL detune/tune, RCPLL reset/calibration, input-buffer calibration, frequency-offset calibration, and final SGMII/QSGMII operating-mode setup.

## Important APIs and Data Structures

- `vsc85xx_sd6g_config_v2()` is the exported configuration routine called by the main MSCC driver after host SerDes mode selection.
- Helper writers such as `vsc85xx_sd6g_pll_cfg_wr()`, `vsc85xx_sd6g_common_cfg_wr()`, `vsc85xx_sd6g_des_cfg_wr()`, `vsc85xx_sd6g_ib_cfg*_wr()`, `vsc85xx_sd6g_dft_cfg*_wr()`, and `vsc85xx_pll5g_cfg0_wr()` encode individual CSR writes.
- `pll5g_detune()` and `pll5g_tune()` modify `PHY_S6G_PLL5G_CFG2` gain bits to unlock/relock the LCPLL around calibration.
- The code relies on `vsc85xx_csr_read()`, `vsc85xx_csr_write()`, `phy_update_mcb_s6g()`, `phy_commit_mcb_s6g()`, `phy_base_read()`, `phy_base_write()`, and `vsc8584_cmd()` from the main MSCC implementation.

## Control Flow

`vsc85xx_sd6g_config_v2()` starts from the standard page, detunes LCPLL, resets RCPLL, programs initial SGMII mission-mode-like values, starts the RCPLL FSM, and polls `PHY_S6G_PLL_STATUS` until calibration completes. It then releases digital reset with transmitter disabled, applies internal frequency offset generation, prepares input-buffer calibration, clocks the GP bit for the required iterations, and polls `PHY_S6G_IB_STATUS0` for calibration completion.

After calibration, the function restores input-buffer mission-mode settings, re-enables the transmitter, disables frequency offset generation, retunes LCPLL, resets RCPLL again, reads `MSCC_PHY_MAC_CFG_FASTLINK`, and switches final parameters based on QSGMII or SGMII. It sends the corresponding embedded-processor MAC configuration command, updates LCPLL and S6G MCBs, writes final PLL/DES/IB/common settings, starts the final RCPLL FSM, waits for PLL calibration, releases lane reset, and commits the final MCB state.

## Dependencies

The file depends on Linux PHY helpers plus MSCC-local register definitions from `mscc.h` and `mscc_serdes.h`. It assumes the main driver has already selected the package/base access context, configured `MSCC_PHY_MAC_CFG_FASTLINK` to SGMII or QSGMII, and can issue processor commands. MCB and CSR access are not implemented here; they are provided by `mscc_main.c`.

## Integration Points

- Called from `vsc8584_config_host_serdes()` and `vsc8514_config_host_serdes()` in `mscc_main.c`.
- Uses MAC configuration values written earlier by the main driver to decide final QSGMII versus SGMII parameters.
- Shares timeout behavior with the main driver through `PROC_CMD_NCOMPLETED_TIMEOUT_MS`.
- Hardware commits are mediated through the main driver's S6G MCB helpers.

## Risks

- The configuration sequence is long and order-sensitive; changing one helper call can break PLL or input-buffer calibration.
- Error handling returns immediately, possibly leaving hardware mid-sequence if a CSR write or poll fails.
- The helper `vsc85xx_sd6g_common_cfg_wr()` accepts `pwd_tx` but does not use it in the register value, which may be intentional or stale.
- If `MSCC_PHY_MAC_CFG_FASTLINK` contains neither QSGMII nor SGMII, the code logs an error but continues into later final programming with the current parameter values.
- Polling relies on hardware status bits and fixed timeout windows; slow or wedged hardware reports `-ETIMEDOUT`.

## Test and Build Signals

Build validation requires `mscc_main.c` and this file to agree on exported helper names and register macros. Runtime validation should cover both SGMII and QSGMII package modes, successful PLL and IB calibration polling, failure propagation on CSR/MCB errors, and link bring-up after the main driver calls host SerDes configuration. Hardware register tracing is useful because most failures are timing or sequence dependent.
