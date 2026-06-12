# Research: sources/linux/arch/arm/mach-socfpga/platsmp.c

## Purpose
This file implements SMP bring-up and minimal hotplug support for SoCFPGA systems. It handles both legacy and Arria10 reset-manager layouts, copies the low-memory trampoline, publishes the real secondary entry point, and enables the SCU.

## Important APIs/Data Structures
Important functions are `socfpga_boot_secondary()`, `socfpga_a10_boot_secondary()`, `socfpga_smp_prepare_cpus()`, `socfpga_cpu_die()`, and `socfpga_cpu_kill()`. Two `struct smp_operations` objects are exported indirectly through `CPU_METHOD_OF_DECLARE` for `"altr,socfpga-smp"` and `"altr,socfpga-a10-smp"`.

## Control Flow
Preparation locates and maps the SCU from DT, then enables it. Secondary boot on both variants resets CPU1, copies `secondary_trampoline` to physical address 0, writes `secondary_startup` to the system-manager register indicated by `socfpga_cpu1start_addr`, flushes caches and outer cache, and finally releases CPU1 from reset using the variant-specific reset-manager offset. Hotplug offlining just loops in `wfi`, while `cpu_kill()` returns success unconditionally.

## Dependencies
It depends on `core.h` globals initialized by `socfpga.c`, the trampoline symbols from `headsmp.S`, ARM SCU support, cache maintenance helpers, and DT CPU-method matching. The implementation is explicitly specialized for a CPU1-only reset path.

## Integration Points
This file is activated through DT CPU-method declarations rather than machine descriptors. It pairs with `socfpga.c` for base-address setup, `headsmp.S` for the trampoline code, and `core.h` for the shared global state.

## Risks
The code assumes secondaries fetch from address 0 and that `socfpga_cpu1start_addr` points at the correct system-manager slot. Hotplug support is intentionally weak, so higher-level code must tolerate CPUs that simply remain in WFI rather than being fully reset or power-gated.

## Test/Build Signals
Build success requires the SCU, cache, and assembly trampoline symbols to resolve. Runtime confirmation is successful secondary CPU boot on both legacy and Arria10 variants and stable behavior after CPU offlining.
