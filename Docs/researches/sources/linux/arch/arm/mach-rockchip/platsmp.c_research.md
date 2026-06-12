# Research: sources/linux/arch/arm/mach-rockchip/platsmp.c

## Purpose
Implements Rockchip ARM SMP setup, secondary-core power control, SRAM trampoline preparation, and CPU hotplug power-off/on support.

## Important APIs/Data Structures
- Power-domain helpers: `pmu_power_domain_is_on()`, `rockchip_get_core_reset()`, and `pmu_set_power_domain()`.
- SMP bring-up helpers: `rockchip_boot_secondary()`, `rockchip_smp_prepare_sram()`, `rockchip_smp_prepare_pmu()`, `rockchip_smp_prepare_cpus()`, and `rk3036_smp_prepare_cpus()`.
- Hotplug hooks: `rockchip_cpu_kill()` and `rockchip_cpu_die()`.
- Global state includes mapped SCU/SRAM pointers, core count, the optional PMU regmap, and the `has_pmu` flag.

## Control Flow
Preparation maps the SCU and SRAM, discovers or fabricates PMU regmap access, sets `rockchip_boot_fn`, and copies the trampoline into SRAM. Secondary boot then powers the target core domain on, writes mailbox values into SRAM for non-A9 parts, and sends an event. CPU kill/die paths reverse the process by flushing coherency and powering the core down through the same PMU/reset-control layer.

## Dependencies
Depends on DT nodes such as `rockchip,pmu`, `rockchip,rk3066-smp-sram`, and `arm,cortex-a9-scu`, along with regmap, reset-control, cacheflush, SCU helpers, and generic ARM SMP APIs.

## Integration Points
Registered through Rockchip-specific `smp_operations` selected by DT `enable-method`. It also shares symbol contracts with `core.h` and `headsmp.S`.

## Risks
This file mixes several SoC families with different bring-up assumptions. Busy-wait loops on PMU state, mailbox conventions in SRAM, and conditional behavior based on `read_cpuid_part()` are all sensitive to hardware revisions and DT accuracy.

## Test/Build Signals
Built only for `CONFIG_SMP`, with an explicit ARMv7 compile flag. Runtime signals are correct secondary CPU enumeration, successful hotplug power-down/up, and absence of PMU/SCU mapping errors.
