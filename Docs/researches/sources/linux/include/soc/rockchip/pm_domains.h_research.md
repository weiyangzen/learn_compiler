# Research: sources/linux/include/soc/rockchip/pm_domains.h

## Purpose
This header exposes small Rockchip PMU domain block/unblock hooks. It lets code coordinate with the Rockchip power-domain driver when a critical section must prevent PMU domain transitions.

## Important APIs/Data Structures
When `CONFIG_ROCKCHIP_PM_DOMAINS` is enabled, it declares `rockchip_pmu_block()` and `rockchip_pmu_unblock()`. When disabled, inline stubs return success for block and do nothing for unblock. No structs are defined.

## Control Flow
A caller enters a protected section by calling `rockchip_pmu_block()`, performs work requiring PMU stability, then calls `rockchip_pmu_unblock()`. Disabled builds keep the same call flow without hardware effect.

## Dependencies
The file is self-contained and depends only on the configuration symbol `CONFIG_ROCKCHIP_PM_DOMAINS`.

## Integration Points
It integrates with Rockchip power-domain management and any drivers that need to temporarily suppress PMU changes during sensitive operations.

## Risks
Callers must pair block and unblock calls. A missing unblock could prevent power-domain transitions; an ignored block error could allow transitions during critical work. Disabled stubs may hide missing PM-domain support in generic code paths.

## Test/Build Signals
Build signals include both enabled and disabled power-domain configurations compiling. Runtime signals include correct nesting/error handling, PM-domain transitions resuming after unblock, and no suspend/resume regressions.
