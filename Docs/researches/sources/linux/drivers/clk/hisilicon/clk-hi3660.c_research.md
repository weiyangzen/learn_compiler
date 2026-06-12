# Research: sources/linux/drivers/clk/hisilicon/clk-hi3660.c

## Purpose
This file implements the full Hi3660 clock topology across several register domains: `crgctrl`, `pmuctrl`, `pctrl`, `sctrl`, and `iomcu`. It uses large static tables plus staged initialization so essential fixed-rate roots are available early and the rest of the tree can be completed later by a platform driver.

## Important APIs/Data Structures
- Static tables cover fixed-rate roots, CRG fixed factors, CRG gate/gate-separate clocks, muxes, dividers, PMU gates, PCTRL gates, SCTRL gates/muxes/dividers, and IOMCU gates.
- `clk_crgctrl_data` is a global pointer used to bridge early and later initialization of the `crgctrl` domain.
- Key functions are `hi3660_clk_crgctrl_early_init()`, `hi3660_clk_crgctrl_init()`, `hi3660_clk_pmuctrl_init()`, `hi3660_clk_pctrl_init()`, `hi3660_clk_sctrl_init()`, `hi3660_clk_iomcu_init()`, and `hi3660_clk_probe()`.

## Control Flow
- `CLK_OF_DECLARE_DRIVER` performs early `crgctrl` initialization, allocating clock storage and registering only fixed-rate roots while pre-filling the remaining slots with `-EPROBE_DEFER`.
- Later, the platform driver resolves a domain-specific init function from OF match data and registers the remaining gate, mux, divider, and fixed-factor clocks for that domain.
- The completed `crgctrl` init logs any residual registration errors that are not `-EPROBE_DEFER`, making partial-tree issues visible.

## Dependencies
- Depends on the Hisilicon common clock helper layer, OF early-init support, platform-driver APIs, and the Hi3660 DT binding header.
- Relies on helper support for both normal and separated gate registers.

## Integration Points
- Splits the SoC clock tree across multiple compatibles: `"hisilicon,hi3660-crgctrl"`, `"hisilicon,hi3660-pctrl"`, `"hisilicon,hi3660-pmuctrl"`, `"hisilicon,hi3660-sctrl"`, and `"hisilicon,hi3660-iomcu"`.
- The early-init/global-pointer pattern lets consumers defer until the main CRG tables are completed while still exposing critical roots very early.
- Internal parent names tie together many subsystems, including multimedia, PCIe, UFS, UART, I2C, GPIO, and IOMCU clocks.

## Risks
- The staged initialization model is subtle: `clk_crgctrl_data` must be initialized exactly once and later completed without corrupting earlier entries.
- Large table-driven topologies are vulnerable to parent-name mistakes and ID drift.
- Partial registration is tolerated, so the system can boot with holes in the clock tree unless logs are monitored.

## Test/Build Signals
- Build coverage is broad because the file exercises fixed-rate, fixed-factor, gate, separated-gate, mux, divider, early-OF, and platform-driver paths.
- Runtime signals include successful early `CLK_OF_DECLARE_DRIVER` execution, later provider completion per compatible, and absence of non-defer registration errors in the CRG completion loop.
