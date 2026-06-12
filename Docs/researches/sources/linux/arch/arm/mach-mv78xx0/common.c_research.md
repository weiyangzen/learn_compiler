# Research: sources/linux/arch/arm/mach-mv78xx0/common.c

## Purpose
This C file implements `mach-mv78xx0` platform support logic for ARM Linux. It provides machine initialization, SMP, power management, interrupt, timer, or board integration behavior that is selected by configuration and then reached through architecture registration hooks.

## Important APIs/Data Structures
- Key local interfaces: functions `mv78xx0_core_index()`, `get_hclk()`, `get_pclk_l2clk()`, `get_tclk()`, `mv78xx0_map_io()`, `clk_init()`, `mv78xx0_ehci0_init()`, `mv78xx0_ehci1_init()`
- External APIs surfaced by includes: `<linux/kernel.h>`, `<linux/init.h>`, `<linux/io.h>`, `<linux/platform_device.h>`, `<linux/serial_8250.h>`, `<linux/ata_platform.h>`, `<linux/clk-provider.h>`, `<linux/ethtool.h>`

## Control Flow
The main execution path centers on `mv78xx0_core_index()`, `get_hclk()`, `get_pclk_l2clk()`, `get_tclk()`, `mv78xx0_map_io()`, `clk_init()`. Most work is one-time machine setup or event-driven callbacks rather than a long-lived algorithmic pipeline.

## Dependencies
Direct dependencies visible in this file include `<linux/kernel.h>`, `<linux/init.h>`, `<linux/io.h>`, `<linux/platform_device.h>`, `<linux/serial_8250.h>`, `<linux/ata_platform.h>`, `<linux/clk-provider.h>`, `<linux/ethtool.h>`, `<asm/hardware/cache-feroceon-l2.h>`, `<asm/mach/map.h>`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
Neighboring machine files consume helpers such as `mv78xx0_core_index()`, `get_hclk()`, `get_pclk_l2clk()`, `get_tclk()`, `mv78xx0_map_io()`, `clk_init()`.

## Risks
Key risks in this file involve machine-specific MMIO assumptions and device-tree/configuration coupling. Bugs here usually show up as early boot hangs, suspend/resume failures, lost interrupts, or hardware blocks that never initialize.

## Test/Build Signals
- No self-tests are defined in the file; validation depends on successful compile, link, and platform boot behavior on matching hardware
