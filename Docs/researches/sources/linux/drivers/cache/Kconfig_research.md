# Research: sources/linux/drivers/cache/Kconfig

## Purpose
This Kconfig file defines the build-time feature gates for cache-maintenance helper drivers under `drivers/cache`, splitting them into DMA-oriented noncoherent-cache helpers and memory-hotplug/cache-coherency maintenance helpers.

## Important APIs/Data Structures
- Menu options: `CACHEMAINT_FOR_DMA` and `CACHEMAINT_FOR_HOTPLUG`.
- Concrete symbols: `AX45MP_L2_CACHE`, `SIFIVE_CCACHE`, `STARFIVE_STARLINK_CACHE`, and `HISI_SOC_HHA`.
- Dependency/select relationships encode the required architecture support and helper frameworks such as `RISCV_NONSTANDARD_CACHE_OPS` and `RISCV_DMA_NONCOHERENT`.

## Control Flow
There is no runtime control flow. Kconfig evaluates dependencies and selects, then the chosen symbols decide which objects are compiled and linked from `drivers/cache/Makefile`.

## Dependencies
- Architecture symbols such as `RISCV`, `ARCH_SIFIVE`, `ARCH_STARFIVE`, `ARM64`, `ACPI`, `GENERIC_CPU_CACHE_MAINTENANCE`, and `COMPILE_TEST`.
- The selected helper frameworks become build prerequisites for the corresponding drivers.

## Integration Points
- `drivers/cache/Makefile` consumes these config symbols directly.
- RISC-V noncoherent DMA support depends on enabling the right controller-specific backend here.
- The HiSilicon HHA driver integrates with the generic cache-coherency framework only when `CACHEMAINT_FOR_HOTPLUG` is enabled.

## Risks
- Misconfigured dependencies can silently omit required cache-maintenance backends and leave hardware running without necessary flush/invalidate support.
- `select` lines pull in framework support automatically, so maintainers need to validate that the selected helpers remain compatible with each driver’s assumptions.

## Test/Build Signals
- Build signal: selected symbols should produce the expected objects in `drivers/cache/Makefile`.
- Configuration signal: menu layout distinguishes DMA maintenance from hotplug-style whole-system maintenance, which helps catch mismatched enablement in defconfigs.
- Runtime issues caused by wrong configuration usually appear as DMA coherency bugs or failed cache-maintenance registration rather than direct Kconfig errors.
