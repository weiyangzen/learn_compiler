# Research: sources/linux/include/soc/rockchip/rk3399_grf.h

## Purpose
This header defines RK3399 PMU General Register Files offsets and bit fields used to read memory configuration from OS register 2.

## Important APIs/Data Structures
It defines `RK3399_PMUGRF_OS_REG2` at offset `0x308`, plus bit masks `RK3399_PMUGRF_OS_REG2_DDRTYPE`, `RK3399_PMUGRF_OS_REG2_BW_CH0`, and `RK3399_PMUGRF_OS_REG2_BW_CH1`. There are no functions or structs.

## Control Flow
Consumers read the PMUGRF OS register and extract DDR type and channel bandwidth fields with the provided `GENMASK()` masks. The header itself has no control flow.

## Dependencies
It relies on `GENMASK()` being visible to includers. There are no explicit includes.

## Integration Points
It integrates with Rockchip memory controller, devfreq, DRAM, or SoC-detection code that needs RK3399 boot-time DRAM information from PMUGRF.

## Risks
The masks are SoC-specific. Reusing them on another Rockchip chip would read wrong fields. Callers must apply the masks with the correct register offset and shift/extract logic.

## Test/Build Signals
Build signals are RK3399 consumers compiling with `GENMASK()` available. Runtime signals include correct decoded DDR type/channel width and expected behavior in memory bandwidth or frequency code.
