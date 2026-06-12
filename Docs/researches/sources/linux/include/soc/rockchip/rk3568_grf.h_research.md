# Research: sources/linux/include/soc/rockchip/rk3568_grf.h

## Purpose
This header defines RK3568 PMU GRF OS register offsets and masks for DRAM type, channel bandwidth, and system register version information.

## Important APIs/Data Structures
It defines `RK3568_PMUGRF_OS_REG2`, `RK3568_PMUGRF_OS_REG2_DRAMTYPE_INFO`, `RK3568_PMUGRF_OS_REG2_BW_CH0`, `RK3568_PMUGRF_OS_REG3`, `RK3568_PMUGRF_OS_REG3_DRAMTYPE_INFO_V3`, and `RK3568_PMUGRF_OS_REG3_SYSREG_VERSION`. There are no callable APIs or data structures.

## Control Flow
Consumers read OS registers 2 and 3 and use the masks to extract DRAM metadata. The file contains no executable logic.

## Dependencies
It relies on `GENMASK()` being available from the including context and has no direct includes.

## Integration Points
It integrates with RK3568 DRAM, memory controller, devfreq, or SoC initialization code that interprets firmware-populated PMUGRF OS registers.

## Risks
Versioned DRAM type fields require callers to choose the right field based on `SYSREG_VERSION` or related logic outside this header. Wrong extraction can misidentify memory type or bandwidth.

## Test/Build Signals
Build signals are RK3568-specific users compiling. Runtime signals include correct register reads on RK3568 boards and correct DDR type/bandwidth decisions.
