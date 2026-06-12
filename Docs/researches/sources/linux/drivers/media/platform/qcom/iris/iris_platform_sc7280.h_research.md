# Research: sources/linux/drivers/media/platform/qcom/iris/iris_platform_sc7280.h

## Purpose
This header supplies SC7280-specific bandwidth, power-domain OPP, clock, and OPP-clock table fragments used by the Gen1 platform data.

## Important APIs/data structures
It defines `sc7280_bw_table_dec`, `sc7280_opp_pd_table`, `sc7280_clk_table`, and `sc7280_opp_clk_table`. The bandwidth table maps macroblocks per second to DDR bandwidth votes; the clock table maps Iris clock types to device-tree clock names such as `iface`, `core`, and `vcodec_core`.

## Control flow
There is no executable control flow. `sc7280_data` in `iris_platform_gen1.c` references the arrays by pointer and size.

## Dependencies
The table types and clock enum come from `iris_platform_common.h` through the including source file.

## Integration points
`iris_power.c` uses the bandwidth table to compute interconnect votes. `iris_probe.c` and `iris_resources.c` use the clock and OPP-domain names during resource initialization.

## Risks
The `opp_clk_tbl` terminates with `NULL`, so consumers relying on OPP clock configuration must preserve that convention. Incorrect bandwidth rows can under-vote memory interconnects and cause decode underruns.

## Test/build signals
Signals include successful SC7280 probe, OPP table registration, clock acquisition, and stable decode at the table's 4K/1080p thresholds.
