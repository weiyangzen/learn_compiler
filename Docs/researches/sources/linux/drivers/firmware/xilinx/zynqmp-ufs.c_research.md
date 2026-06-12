# Research: sources/linux/drivers/firmware/xilinx/zynqmp-ufs.c

## Purpose
This file exports ZynqMP firmware helpers used by UFS support. It reads secure firmware-protected PMC IOU SLCR and EFUSE cache registers to check M-PHY/SRAM readiness, set SRAM bypass mode, and obtain UFS calibration values.

## Important APIs and Data Structures
- Register node IDs identify PMC IOU SLCR and EFUSE cache secure register spaces.
- Register offsets cover SRAM control/status, M-PHY TX/RX config-ready state, and UFS calibration value storage.
- Bit masks define SRAM init done, external load done, bypass mode, and TX/RX config-ready bits.
- `zynqmp_pm_is_mphy_tx_rx_config_ready()` reads TX/RX config readiness and returns a boolean.
- `zynqmp_pm_is_sram_init_done()` reads SRAM initialization status and returns a boolean.
- `zynqmp_pm_set_sram_bypass()` updates SRAM CSR bits via secure masked write.
- `zynqmp_pm_get_ufs_calibration_values()` reads the UFS calibration value from EFUSE cache.

## Control Flow
The readiness helpers validate output pointers, call `zynqmp_pm_sec_read_reg()`, mask the relevant bits, and store true when the masked value is nonzero. SRAM bypass first reads the current SRAM CSR value, clears the external-load-done bit, sets the bypass bit, and writes bits 1 through 2 back with `zynqmp_pm_sec_mask_write_reg()`. Calibration reading is a direct secure register read into the caller-provided pointer.

## Dependencies
- Secure register read/write firmware helpers from `<linux/firmware/xlnx-zynqmp.h>`.
- Bit macros such as `BIT()` and `GENMASK()`.
- Module/export infrastructure.

## Integration Points
- UFS host/controller code can call these exported GPL symbols during PHY/controller initialization.
- The helper hides secure register node IDs and offsets from UFS clients.
- It is built as part of `CONFIG_ZYNQMP_FIRMWARE`, alongside the core firmware driver.

## Risks
- `zynqmp_pm_get_ufs_calibration_values()` does not validate `val`; it relies on `zynqmp_pm_sec_read_reg()` or the caller to handle invalid pointers.
- Boolean readiness treats any nonzero masked value as ready, including partially set `TX_RX_CFG_RDY_MASK` bits.
- SRAM bypass writes only bits 1 and 2 but computes the value from a full register read; future register-layout changes need mask review.
- All operations depend on firmware allowing secure register access for these node IDs and offsets.

## Test/Build Signals
- Build requires ZynqMP firmware secure register APIs.
- Runtime tests should check exported symbol linkage from UFS code, successful secure reads, correct false/true readiness interpretation, and SRAM bypass write success.
- Hardware bring-up can compare calibration values and CSR transitions against expected firmware/register documentation.
