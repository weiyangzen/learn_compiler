# Research: sources/linux/include/soc/rockchip/rk3588_grf.h

## Purpose
This header defines RK3588 PMU GRF OS register offsets and masks for DRAM type, bandwidth, channel information, system-register version, and LPDDR5 bank/CKR mode.

## Important APIs/Data Structures
Key constants include `RK3588_PMUGRF_OS_REG2`, `RK3588_PMUGRF_OS_REG2_DRAMTYPE_INFO`, `BW_CH0`, `BW_CH1`, `CH_INFO`, `RK3588_PMUGRF_OS_REG3`, `DRAMTYPE_INFO_V3`, `SYSREG_VERSION`, and OS register offsets 4 through 6. LPDDR5-specific masks are `RK3588_PMUGRF_OS_REG6_LP5_BANK_MODE` and `RK3588_PMUGRF_OS_REG6_LP5_CKR`.

## Control Flow
There is no executable logic. Consumers read the PMUGRF OS registers and decode fields with these masks to determine memory configuration and LPDDR5 mode.

## Dependencies
It depends on `BIT()` and `GENMASK()` from Linux bit helpers being available through includers.

## Integration Points
It integrates with RK3588 memory controller, devfreq, DRAM initialization/description, and performance code that needs bootloader-provided memory topology.

## Risks
The fields are highly SoC-specific and some are versioned. Misapplying RK3588 masks to a different SoC or ignoring system register version can lead to incorrect memory type, width, or LPDDR5 mode handling.

## Test/Build Signals
Build signals are RK3588 users compiling with bit helpers. Runtime signals include decoded memory topology matching board configuration and correct LPDDR5 mode-dependent behavior.
