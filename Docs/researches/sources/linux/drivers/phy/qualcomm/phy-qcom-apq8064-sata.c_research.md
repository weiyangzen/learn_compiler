# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-apq8064-sata.c

## Purpose
This file implements the Qualcomm APQ8064 SATA SerDes/PHY driver. It powers and calibrates the SATA PHY and UNIPHY PLL through a fixed MMIO register sequence, then exposes init/exit via the generic PHY framework.

## Important APIs/Data Structures
- `struct qcom_apq8064_sata_phy` stores MMIO base, configuration clock, and device pointer.
- `poll_timeout()` wraps `readl_relaxed_poll_timeout()` for lock and calibration status bits.
- `qcom_apq8064_sata_phy_ops` implements `.init` and `.exit`.

## Control Flow
Probe maps the MMIO resource, creates the generic PHY, gets and enables the `cfg` clock, then registers a simple provider. Init writes SATA power-down and calibration registers, programs PLL reference, calibration, SDM, SSC, and lock-detect registers, powers the PLL, waits for PLL lock, waits for TX and RX calibration, then writes final functional-mode CDR, align, OOB, equalization, and drive settings. Exit powers down the PHY and PLL.

## Dependencies
The driver depends on generic PHY, clk APIs, platform MMIO mapping, polling helpers, delays, and OF matching for `qcom,apq8064-sata-phy`.

## Integration Points
The SATA controller consumes this PHY through a simple phandle. The `cfg` clock is enabled for the driver's lifetime after probe and disabled on remove.

## Risks
The init sequence is a hard-coded register program with long poll timeouts; any hardware revision difference can fail lock or calibration. Probe manually disables the clock only if provider registration fails, relying on remove for normal cleanup.

## Test/Build Signals
Signals include successful `cfg` clock enable, no timeout on `UNIPHY_PLL_STATUS`, `SATA_PHY_TX_IMCAL_STAT`, or `SATA_PHY_RX_IMCAL_STAT`, and SATA link bring-up after generic PHY init.
