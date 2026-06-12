# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-ipq806x-usb.c

## Purpose
This file implements Qualcomm IPQ806x DesignWare USB3 high-speed and super-speed PHY support. It provides separate init/exit sequences selected by compatible string, manages reference clocks, programs QSCRATCH registers, and uses SSPHY CR protocol accesses for super-speed tuning and workarounds.

## Important APIs/Data Structures
- `struct usb_phy` stores MMIO base, device, optional XO clock, required reference clock, and tuning values.
- `struct phy_drvdata` bundles `struct phy_ops` and required reference clock rate for HS or SS variants.
- `usb_phy_write_readback()` updates QSCRATCH registers and verifies masked writes.
- `usb_ss_read_phycreg()` and `usb_ss_write_phycreg()` implement the SSPHY CR protocol with latch polling.

## Control Flow
Probe allocates state, maps the MMIO resource, gets and rates the `ref` clock, optionally gets `xo`, reads optional tuning properties or defaults, creates a generic PHY with match-data ops, and registers a simple provider. HS init enables clocks, writes UTMI/clamp/VBUS-valid/common-on control bits, waits, and disables VBUS/ID filters through `QSCRATCH_GENERAL_CFG`. SS init enables clocks, toggles PHY reset, selects reference pad based on XO availability, waits for reference stability, enables SS PHY and lane power, applies CR-protocol workarounds and RX/TX tuning, writes MPLL, and updates QSCRATCH parameter control. Exit disables clocks; SS exit also clears enable/reference bits and programs low-power state fields.

## Dependencies
The driver depends on generic PHY, clk APIs, platform MMIO mapping, OF/device properties, regmap/syscon headers, bitfield helpers, polling helpers, and delay APIs.

## Integration Points
The DWC3 USB controller consumes either `qcom,ipq806x-usb-phy-hs` or `qcom,ipq806x-usb-phy-ss` as a generic PHY. Device-tree tuning properties `qcom,rx-eq`, `qcom,tx-deamp_3_5db`, and `qcom,mpll` adjust super-speed parameters.

## Risks
The optional XO clock is represented by NULL after `devm_clk_get()` failure, but the init paths still call `clk_prepare_enable()` and `clk_disable_unprepare()` with that pointer; this relies on clock API tolerance for NULL or risks faults depending on implementation. CR protocol latch timeouts abort SS init after clocks are already enabled without explicit unwind in the error path. Hardware workarounds require exact register addresses and double-read behavior.

## Test/Build Signals
Signals include successful ref clock rate setting to 60 MHz for HS or 125 MHz for SS, no CR latch timeouts, verified QSCRATCH writes, and successful USB enumeration at expected speed. Build selection is through `CONFIG_PHY_QCOM_IPQ806X_USB`.
