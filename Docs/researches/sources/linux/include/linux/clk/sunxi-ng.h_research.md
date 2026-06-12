# Research: sources/linux/include/linux/clk/sunxi-ng.h

## Purpose
This header exposes Allwinner sunxi-ng clock helpers for MMC timing mode and RTC CCU probing.

## Important APIs/Data Structures
Public APIs are `sunxi_ccu_set_mmc_timing_mode(struct clk *clk, bool new_mode)`, `sunxi_ccu_get_mmc_timing_mode(struct clk *clk)`, and `sun6i_rtc_ccu_probe(struct device *dev, void __iomem *reg)`.

## Control Flow
MMC code can set or read the timing mode through a clock handle. RTC-related platform code probes the RTC clock control unit using device and MMIO base inputs.

## Dependencies
It depends on `struct clk`, `struct device`, `bool`, and `void __iomem`. It provides declarations only, with no disabled-config stubs.

## Integration Points
The header connects Allwinner MMC and RTC drivers to sunxi-ng common clock unit internals.

## Risks
The helper interface bypasses generic clock operations for MMC timing mode, so callers must know they are using a compatible sunxi-ng clock. Missing implementation causes link failures if used outside supported builds.

## Test/Build Signals
Build signals are resolved sunxi-ng helper symbols. Runtime signals include correct MMC timing-mode transitions and successful RTC CCU probe.
