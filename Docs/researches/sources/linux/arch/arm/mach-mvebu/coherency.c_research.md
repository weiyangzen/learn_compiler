# Research: sources/linux/arch/arm/mach-mvebu/coherency.c

## Purpose
This C file implements `mach-mvebu` platform support logic for ARM Linux. It provides machine initialization, SMP, power management, interrupt, timer, or board integration behavior that is selected by configuration and then reached through architecture registration hooks.

## Important APIs/Data Structures
- Key local interfaces: functions `armada_xp_clear_shared_l2()`, `armada_xp_clear_l2_starting()`, `armada_370_coherency_init()`, `armada_375_380_coherency_init()`, `for_each_compatible_node()`, `coherency_type()`, `set_cpu_coherent()`, `coherency_available()`; data structures `struct device *dev = __dev;`, `struct resource res;`, `struct device_node *cpu_config_np;`, `struct device_node *cache_dn;`, `struct property *p;`; enums `enum {`; macros/constants `pr_fmt(fmt)`, `IO_SYNC_BARRIER_CTL_OFFSET`, `CPU_CONFIG_SHARED_L2`
- External APIs surfaced by includes: `<linux/kernel.h>`, `<linux/init.h>`, `<linux/of_address.h>`, `<linux/io.h>`, `<linux/smp.h>`, `<linux/dma-map-ops.h>`, `<linux/platform_device.h>`, `<linux/slab.h>`

## Control Flow
The main execution path centers on `armada_xp_clear_shared_l2()`, `armada_xp_clear_l2_starting()`, `armada_370_coherency_init()`, `armada_375_380_coherency_init()`, `for_each_compatible_node()`, `coherency_type()`. Most work is one-time machine setup or event-driven callbacks rather than a long-lived algorithmic pipeline.

## Dependencies
Direct dependencies visible in this file include `<linux/kernel.h>`, `<linux/init.h>`, `<linux/of_address.h>`, `<linux/io.h>`, `<linux/smp.h>`, `<linux/dma-map-ops.h>`, `<linux/platform_device.h>`, `<linux/slab.h>`, `<linux/mbus.h>`, `<linux/pci.h>`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
Neighboring machine files consume helpers such as `armada_xp_clear_shared_l2()`, `armada_xp_clear_l2_starting()`, `armada_370_coherency_init()`, `armada_375_380_coherency_init()`, `for_each_compatible_node()`, `coherency_type()`.

## Risks
Key risks in this file involve machine-specific MMIO assumptions and device-tree/configuration coupling. Bugs here usually show up as early boot hangs, suspend/resume failures, lost interrupts, or hardware blocks that never initialize.

## Test/Build Signals
- No self-tests are defined in the file; validation depends on successful compile, link, and platform boot behavior on matching hardware
