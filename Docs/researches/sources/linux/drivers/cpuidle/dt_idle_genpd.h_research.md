# Research: sources/linux/drivers/cpuidle/dt_idle_genpd.h

## Purpose
Declares the DT/genpd helper interface used by cpuidle drivers to create CPU PM domains and attach CPUs to them.

## Important APIs/Data Structures
- `dt_idle_pd_free()`, `dt_idle_pd_alloc()`
- `dt_idle_pd_init_topology()`, `dt_idle_pd_remove_topology()`
- `dt_idle_attach_cpu()`, `dt_idle_detach_cpu()`
- Conditional stubs that return `NULL` or `0` when `CONFIG_DT_IDLE_GENPD` is disabled

## Control Flow
This header is compile-time glue only. It switches between real declarations and inline no-op implementations so callers do not need their own `#ifdef CONFIG_DT_IDLE_GENPD` blocks.

## Dependencies
Depends on forward declarations for `struct device_node`, `struct generic_pm_domain`, and `struct device`, plus the `CONFIG_DT_IDLE_GENPD` build option.

## Integration Points
Included by topology-aware cpuidle drivers such as `cpuidle-riscv-sbi.c`. It is the public interface for the local DT/genpd helper implementation.

## Risks
Stubbed return values can silently disable topology-aware behavior if callers do not treat `NULL` or `0` as “feature unavailable”. Signature mismatches would break multiple drivers at compile time.

## Test/Build Signals
Primary signal is successful compilation in both `CONFIG_DT_IDLE_GENPD=y` and `n` configurations and correct caller behavior under each.
