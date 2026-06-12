# Research: sources/linux/drivers/soc/ti/pm33xx.c

## Purpose
Provides AM33xx/AM43xx platform power-management glue for suspend, standby, RTC-only suspend, SRAM-resident WFI/resume code, EMIF self-refresh support, and wakeup M3 firmware coordination.

## Important APIs/Data Structures
The driver consumes `struct am33xx_pm_platform_data`, `struct am33xx_pm_sram_addr`, EMIF SRAM tables, `struct wkup_m3_ipc`, and `struct platform_suspend_ops`. Important functions include `am33xx_pm_probe`, `am33xx_push_sram_idle`, `am33xx_do_sram_idle`, `am33xx_pm_suspend`, `am33xx_pm_begin`, `am33xx_pm_end`, and `am33xx_pm_set_ipc_ops`.

## Control Flow
Probe validates machine compatibility, obtains platform PM ops and SRAM symbol addresses, maps the AM43xx GIC distributor, gets the wakeup M3 IPC handle, allocates OCMC SRAM pools, sets up RTC scratch registers, copies WFI/EMIF/RO data into SRAM, informs M3 of memory type and resume address, registers suspend ops, enables runtime PM, and calls platform PM init. Suspend begin programs M3 low-power state; enter either executes RTC-only DDR self-refresh flow or normal SRAM WFI flow; end clears RTC scratch state, retriggers RTC wake IRQs when needed, and finishes platform suspend.

## Dependencies
Depends on platform data supplied by AM33xx core PM code, SRAM genpools from MPU nodes, TI EMIF SRAM helpers, wakeup M3 IPC, RTC/OMAP RTC support, nvmem scratch registers, clock context save/restore, runtime PM, and ARM suspend/cpu-suspend support.

## Integration Points
Registers kernel suspend operations for AM33xx/AM43xx systems and calls into `wkup_m3_ipc.c` for low-power firmware commands. It integrates with RTC-only bootloader support through scratch registers and with EMIF code copied into SRAM for DDR self-refresh.

## Risks
Many resources are global and probe ordering is strict; missing M3 IPC, RTC, SRAM pools, or EMIF memory type can defer or disable PM. RTC-only mode depends on bootloader scratch magic and manual GIC pending-bit retriggering. SRAM allocation uses different sizes for code and data, so symbol-size mismatches can corrupt low-power code.

## Test/Build Signals
Build with `CONFIG_SUSPEND`, OMAP RTC, TI EMIF SRAM, SRAM genalloc, wakeup M3 IPC, and AM33xx platform PM data. Runtime signals include successful probe, suspend/resume through standby and mem states, M3 status code 0, reported wakeup source, RTC-only resume on supported bootloaders, and no SRAM copy or CM3 IPC failures.
