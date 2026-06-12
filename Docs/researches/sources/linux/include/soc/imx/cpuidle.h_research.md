# Research: sources/linux/include/soc/imx/cpuidle.h

## Purpose
Declares i.MX6Q CPU-idle coordination hooks for FEC IRQ usage. It lets networking code inform cpuidle when FEC IRQs are in use or unused so idle behavior can account for wake/interrupt constraints.

## Important APIs/Data Structures
When both `CONFIG_CPU_IDLE` and `CONFIG_SOC_IMX6Q` are enabled, `imx6q_cpuidle_fec_irqs_used()` and `imx6q_cpuidle_fec_irqs_unused()` are real declarations. Otherwise static inline no-op stubs are provided.

## Control Flow
A FEC or platform user calls the `used` hook when FEC IRQs must be considered by cpuidle and calls the `unused` hook when that constraint is removed. On unsupported builds the calls compile away.

## Dependencies
Depends on CPU idle and i.MX6Q SoC Kconfig symbols. No explicit includes are needed.

## Integration Points
Connects i.MX Ethernet/FEC interrupt use with i.MX6Q cpuidle platform code while keeping callers buildable across configurations.

## Risks
Mismatched used/unused calls can leave cpuidle in an overly restricted or overly permissive state. Stubs mean callers cannot rely on side effects unless the exact config is enabled.

## Test/Build Signals
Build signals include FEC/platform users compiling with and without CPU idle support. Runtime signals include balanced hook calls around FEC IRQ use and expected idle-state availability on i.MX6Q.
