# Research: sources/linux/arch/arm/mach-omap2/omap_hwmod_81xx_data.c

## Purpose
Defines the TI81xx/DM81xx `omap_hwmod` inventory for buses and peripherals such as MPU, UART, I2C, GPIO, GPMC, USB, MMC, timers, EMAC, SATA, mailbox, and spinbox. The file is the SoC data source that describes how those hardware modules are connected to the OMAP hwmod framework.

## Important APIs/Data Structures
- `struct omap_hwmod`, `struct omap_hwmod_ocp_if`, `struct omap_hwmod_class`, and `struct omap_hwmod_class_sysconfig` are the dominant data structures.
- Per-device class/sysconfig blocks describe reset/idlemode register layout for RTC, UART, watchdog, I2C, GPIO, GPMC, USB, timers, EMAC, SATA, MMC, McSPI, mailbox, and spinbox.
- `dm814x_hwmod_ocp_ifs[]` and `dm816x_hwmod_ocp_ifs[]` are the final registration manifests.
- `dm814x_hwmod_init()` and `dm816x_hwmod_init()` are the exported init entry points.

## Control Flow
- Most of the file is static data declaration: bus fabrics are declared first, then peripherals, then OCP interconnect links from masters to slaves.
- SoC-specific registration happens at the end. `dm814x_hwmod_init()` or `dm816x_hwmod_init()` calls `omap_hwmod_init()` and then `omap_hwmod_register_links()` on the corresponding OCP interface array.
- Registration order matters because the link arrays encode the topology consumed by later device creation paths.

## Dependencies
- Pulls in `omap_hwmod_common_data.h` for shared hwmod class declarations and sysconfig layouts.
- Uses TI81xx register definitions from headers such as `cm81xx.h`, `ti81xx.h`, and `wd_timer.h`.
- Depends on the generic OMAP hwmod core to interpret these tables.

## Integration Points
- Consumed by TI81xx SoC init code that selects `dm814x_hwmod_init()` or `dm816x_hwmod_init()`.
- Supplies hwmod metadata used by platform-device population, clock/reset management, and module idle/enable flows.
- Closely related to TI81xx powerdomain data in `powerdomains3xxx_data.c`; both describe the same hardware from different management layers.

## Risks
- The file is table-heavy, so wrong `clkctrl_offs`, OCP addresses, or class flags can break probe, reset, or idle behavior with little compile-time protection.
- Comments already note partially disabled paths such as mailbox and shared clockctrl cases; enabling those incorrectly risks hangs or duplicate control of shared registers.
- Registration arrays are manually curated, so omissions silently drop peripherals from the hwmod graph.

## Test/Build Signals
- Primary signal is successful ARM OMAP build and link against the hwmod core.
- Runtime validation comes from successful TI81xx boot, peripheral probe, and absence of hwmod registration errors from `omap_hwmod_register_links()`.
- There are no unit tests in this file; regressions usually appear as missing devices, bad clocks, or suspend/idle failures.
