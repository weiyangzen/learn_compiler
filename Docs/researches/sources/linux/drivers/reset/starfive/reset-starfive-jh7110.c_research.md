# Research: sources/linux/drivers/reset/starfive/reset-starfive-jh7110.c

## Purpose
Registers StarFive JH7110 reset controllers for system, always-on, STG, ISP, and video-output domains via auxiliary devices from the clock driver.

## Important APIs/Data Structures
`struct jh7110_reset_info` stores reset count and assert/status offsets. Static instances describe SYS, AON, STG, ISP, and VOUT domains.

## Control Flow
Auxiliary probe reads domain info from `driver_data`, obtains the parent base from `jh71x0_reset_adev`, and calls `reset_starfive_jh71x0_register()` with domain-specific assert/status offsets and reset count. No asserted-status table is used for JH7110.

## Dependencies
Depends on auxiliary bus, StarFive clock/reset auxiliary structures, shared JH71x0 reset helper, and JH7110 reset binding IDs.

## Integration Points
Auxiliary names are `clk_starfive_jh7110_sys.rst-sys`, `.rst-aon`, `.rst-stg`, `.rst-isp`, and `.rst-vo`. The reset OF node is the parent clock device node.

## Risks
Probe requires a valid base pointer from the parent auxiliary data. Domain offsets and reset counts must match the clock controller register map.

## Test/Build Signals
Build requires the StarFive JH7110 clock support headers. Runtime validation should confirm all auxiliary domains register and status polling behaves with default polarity.
