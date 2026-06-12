# Research: sources/linux/drivers/gpu/drm/lima/lima_regs.h

## Purpose
Central register map for the Lima DRM driver, covering Mali Utgard PMU, L2 cache, GP, PP, and MMU blocks. It gives the rest of the Lima driver symbolic offsets, bit fields, command values, interrupt masks, and VM page-table flags.

## Important APIs/Data Structures
Defines PMU masks such as `LIMA_PMU_POWER_GP0_MASK`, cache commands such as `LIMA_L2_CACHE_COMMAND_CLEAR_ALL`, GP/PP command and IRQ masks, MMU command/status definitions, and VM flags including `LIMA_VM_FLAG_PRESENT` and `LIMA_VM_FLAGS_CACHE`. The grouped masks `LIMA_GP_IRQ_MASK_USED`, `LIMA_PP_IRQ_MASK_USED`, and error masks are the most important compound definitions.

## Control Flow
There is no executable control flow; the file constrains hardware control flow by defining which bits other Lima units write or test during reset, power, scheduling, MMU enablement, page faults, and IRQ completion.

## Dependencies
Depends only on kernel bit macros such as `BIT()` and `GENMASK()` being available through includers. It is included by VM and hardware block implementations that need register constants.

## Integration Points
The constants are integration points between scheduler, MMU, L2 cache, GP, PP, and power-management code. `lima_vm.c` consumes VM page flags directly, while processor and interrupt handlers use the GP/PP/MMU register groups.

## Risks
Incorrect bit values can cause hangs, missed interrupts, bad page-table entries, or wrong power sequencing. The Mali450 PMU comments show variant-specific behavior, so using Mali-400 style PP power masks on Mali450 would be risky.

## Test/Build Signals
Build signal is compile-time use by Lima objects; there are no unit tests in this file. Runtime validation comes from successful GPU probe, job execution, MMU page fault handling, and absence of interrupt storms or hangs.
