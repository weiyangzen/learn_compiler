# Research: sources/linux/drivers/media/platform/qcom/iris/iris_resources.c

## Purpose
This file provides low-level resource operations for interconnect bandwidth, OPP rate selection, power-domain toggling, and logical clock enable/disable.

## Important APIs/data structures
Exported functions are `iris_set_icc_bw()`, `iris_unset_icc_bw()`, `iris_opp_set_rate()`, `iris_enable_power_domains()`, `iris_disable_power_domains()`, `iris_prepare_enable_clock()`, and `iris_disable_unprepare_clock()`. Internal `iris_get_clk_by_type()` maps `enum platform_clk_type` to a clock handle using platform clock tables and `core->clock_tbl`.

## Control flow
Bandwidth voting clamps the requested video-memory vote between platform min/max and skips small deltas below `BW_THRESHOLD`. OPP selection uses `devfreq_recommended_opp()` and `dev_pm_opp_set_opp()`. Power-domain enable first raises OPP to `ULONG_MAX`, then runtime-resumes the domain device; disable drops OPP to zero and runtime-puts the domain.

## Dependencies
It depends on Linux clocks, devfreq, interconnect, OPP, PM runtime/domain, reset headers, and `iris_core`/platform data.

## Integration points
`iris_power.c` calls interconnect and OPP APIs. VPU generation files call clock and power-domain helpers during controller and hardware power transitions.

## Risks
`iris_enable_power_domains()` returns a positive runtime-PM usage count as success, so callers must treat only negative values as failures. Clock lookup returns `NULL` when platform clock tables and bulk clock IDs diverge.

## Test/build signals
Runtime validation should observe correct ICC votes, OPP transitions, clock prepare/unprepare balance, and PM-domain usage count balance through stream-on/off and suspend/resume cycles.
