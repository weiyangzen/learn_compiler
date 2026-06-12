# Research: sources/linux/drivers/media/platform/qcom/iris/iris_resources.h

## Purpose
This header exposes the Iris resource-management API used by power and VPU generation code.

## Important APIs/data structures
It declares OPP, power-domain, interconnect, and clock helper functions: `iris_opp_set_rate()`, `iris_enable_power_domains()`, `iris_disable_power_domains()`, `iris_unset_icc_bw()`, `iris_set_icc_bw()`, `iris_disable_unprepare_clock()`, and `iris_prepare_enable_clock()`.

## Control flow
There is no header control flow. The function set forms the imperative resource surface below higher-level stream and VPU power code.

## Dependencies
The header forward-declares `struct iris_core` but uses `struct device` and `enum platform_clk_type`, so including files must already include Linux device and platform common definitions.

## Integration points
Included by `iris_probe.c`, `iris_power.c`, and VPU files to initialize and manipulate runtime resources.

## Risks
The header does not include the types it references, making include order important. Mismatched logical clock types and platform tables will fail at runtime rather than compile time.

## Test/build signals
Compile all dependent translation units to catch include-order regressions. Runtime tests should exercise each exported resource path through VPU power-on/off and power scaling.
