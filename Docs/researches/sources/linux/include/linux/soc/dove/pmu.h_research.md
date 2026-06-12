# Research: sources/linux/include/linux/soc/dove/pmu.h

## Purpose
Defines initialization data and entry points for Marvell Dove PMU power-domain setup.

## Important APIs/Data Structures
`struct dove_pmu_domain_initdata` describes a domain name, power-down bit, and optional parent. `struct dove_pmu_initdata` supplies the PMU base and domain descriptor array. APIs are `dove_init_pmu_legacy()` and `dove_init_pmu()`.

## Control Flow
Legacy board code passes static PMU domain data to `dove_init_pmu_legacy()`. Standard platform code calls `dove_init_pmu()`, whose implementation registers domains and programs PMU state.

## Dependencies
Depends on basic Linux types and Dove PMU register layout in the implementation.

## Integration Points
Dove platform initialization uses this to register SoC power domains consumed by device drivers and suspend/resume code.

## Risks
Incorrect power-down bit assignments can toggle the wrong domain. Bad parent relationships can sequence power incorrectly.

## Test/Build Signals
Build signals are Dove PMU platform code compiling. Runtime signals include registered domains and reliable on/off transitions through suspend and resume.
