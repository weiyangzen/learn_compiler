# Research: sources/linux/arch/arm/mach-mvebu/kirkwood.c

## Purpose
This C file implements `mach-mvebu` platform support logic for ARM Linux. It provides machine initialization, SMP, power management, interrupt, timer, or board integration behavior that is selected by configuration and then reached through architecture registration hooks.

## Important APIs/Data Structures
- Key local interfaces: functions `kirkwood_cpufreq_init()`, `kirkwood_cpuidle_init()`, `kirkwood_dt_eth_fixup()`, `for_each_compatible_node()`, `kirkwood_disable_mbus_error_propagation()`, `kirkwood_dt_init()`, `DT_MACHINE_START()`; registration/entry hooks `DT_MACHINE_START(KIRKWOOD_DT, "Marvell Kirkwood (Flattened Device Tree)")`; data structures `struct device_node *np;`, `struct device_node *pnp = of_get_parent(np);`, `struct clk *clk;`, `struct property *pmac;`; macros/constants `MV643XX_ETH_MAC_ADDR_LOW`, `MV643XX_ETH_MAC_ADDR_HIGH`
- External APIs surfaced by includes: `<linux/clk.h>`, `<linux/kernel.h>`, `<linux/init.h>`, `<linux/mbus.h>`, `<linux/of.h>`, `<linux/of_address.h>`, `<linux/of_net.h>`, `<linux/of_platform.h>`

## Control Flow
The file is reached through architecture hooks such as `DT_MACHINE_START(KIRKWOOD_DT, "Marvell Kirkwood (Flattened Device Tree)")`. The main execution path centers on `kirkwood_cpufreq_init()`, `kirkwood_cpuidle_init()`, `kirkwood_dt_eth_fixup()`, `for_each_compatible_node()`, `kirkwood_disable_mbus_error_propagation()`, `kirkwood_dt_init()`. Most work is one-time machine setup or event-driven callbacks rather than a long-lived algorithmic pipeline.

## Dependencies
Direct dependencies visible in this file include `<linux/clk.h>`, `<linux/kernel.h>`, `<linux/init.h>`, `<linux/mbus.h>`, `<linux/of.h>`, `<linux/of_address.h>`, `<linux/of_net.h>`, `<linux/of_platform.h>`, `<linux/platform_device.h>`, `<linux/slab.h>`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
It integrates with the ARM machine layer through `DT_MACHINE_START(KIRKWOOD_DT, "Marvell Kirkwood (Flattened Device Tree)")`.

## Risks
Key risks in this file involve machine-specific MMIO assumptions and device-tree/configuration coupling. Bugs here usually show up as early boot hangs, suspend/resume failures, lost interrupts, or hardware blocks that never initialize.

## Test/Build Signals
- Boot/runtime signal: registration hooks in this file must be reachable during ARM machine discovery or SMP/timer setup
