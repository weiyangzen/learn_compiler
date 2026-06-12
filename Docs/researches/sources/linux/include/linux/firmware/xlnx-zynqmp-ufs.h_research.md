# Research: sources/linux/include/linux/firmware/xlnx-zynqmp-ufs.h

## Purpose
This header declares firmware calls used by AMD/Xilinx UFS support. The APIs query MPHY and SRAM readiness, request SRAM bypass, and retrieve UFS calibration values.

## Important APIs/Data Structures
- `zynqmp_pm_is_mphy_tx_rx_config_ready(bool *is_ready)` reports whether MPHY TX/RX configuration is complete.
- `zynqmp_pm_is_sram_init_done(bool *is_done)` reports SRAM initialization completion.
- `zynqmp_pm_set_sram_bypass()` asks firmware to bypass SRAM.
- `zynqmp_pm_get_ufs_calibration_values(u32 *val)` retrieves calibration data.

## Control Flow
A UFS driver calls the readiness queries during bring-up, waits or branches based on the boolean outputs, optionally sets SRAM bypass, and reads calibration values before configuring the controller or PHY. The actual firmware transport is implemented behind the declarations.

## Dependencies
The header is gated by `IS_REACHABLE(CONFIG_ZYNQMP_FIRMWARE)`. It depends on standard Linux boolean and `u32` types supplied by surrounding includes.

## Integration Points
It is included from `xlnx-zynqmp.h`, tying UFS-specific firmware services into the broader ZynqMP/Versal PM firmware interface.

## Risks
Callers must check both the function return code and the output boolean/value. When firmware support is not reachable, every helper returns `-ENODEV` and does not provide useful output. Using calibration values before firmware reports readiness can misconfigure UFS hardware.

## Test/Build Signals
Build coverage should include enabled and disabled ZynqMP firmware configurations. Runtime signals include readiness booleans changing as expected, successful bypass command return, plausible calibration values, and graceful fallback on `-ENODEV`.
