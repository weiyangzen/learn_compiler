# Research: sources/linux/arch/arm/mach-mvebu/system-controller.c

## Purpose
This C file implements `mach-mvebu` platform support logic for ARM Linux. It provides machine initialization, SMP, power management, interrupt, timer, or board integration behavior that is selected by configuration and then reached through architecture registration hooks.

## Important APIs/Data Structures
- Key local interfaces: functions `mvebu_restart()`, `mvebu_system_controller_get_soc_id()`, `mvebu_armada375_smp_wa_init()`, `mvebu_system_controller_set_cpu_boot_addr()`, `mvebu_system_controller_init()`; data structures `struct mvebu_system_controller {`, `struct device_node *np;`, `struct resource res;`; macros/constants `ARMADA_375_CRYPT0_ENG_TARGET`, `ARMADA_375_CRYPT0_ENG_ATTR`
- External APIs surfaced by includes: `<linux/kernel.h>`, `<linux/init.h>`, `<linux/of_address.h>`, `<linux/io.h>`, `<linux/reboot.h>`, `"common.h"`, `"mvebu-soc-id.h"`, `"pmsu.h"`

## Control Flow
The main execution path centers on `mvebu_restart()`, `mvebu_system_controller_get_soc_id()`, `mvebu_armada375_smp_wa_init()`, `mvebu_system_controller_set_cpu_boot_addr()`, `mvebu_system_controller_init()`. Most work is one-time machine setup or event-driven callbacks rather than a long-lived algorithmic pipeline.

## Dependencies
Direct dependencies visible in this file include `<linux/kernel.h>`, `<linux/init.h>`, `<linux/of_address.h>`, `<linux/io.h>`, `<linux/reboot.h>`, `"common.h"`, `"mvebu-soc-id.h"`, `"pmsu.h"`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
Neighboring machine files consume helpers such as `mvebu_restart()`, `mvebu_system_controller_get_soc_id()`, `mvebu_armada375_smp_wa_init()`, `mvebu_system_controller_set_cpu_boot_addr()`, `mvebu_system_controller_init()`.

## Risks
Key risks in this file involve machine-specific MMIO assumptions and device-tree/configuration coupling. Bugs here usually show up as early boot hangs, suspend/resume failures, lost interrupts, or hardware blocks that never initialize.

## Test/Build Signals
- No self-tests are defined in the file; validation depends on successful compile, link, and platform boot behavior on matching hardware
