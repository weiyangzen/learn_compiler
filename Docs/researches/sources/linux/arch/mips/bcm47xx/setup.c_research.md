# Research: sources/linux/arch/mips/bcm47xx/setup.c

## Purpose
Central BCM47xx bootstrap file for bus registration, machine restart/halt hooks, device setup, board detection, and late helper registration.

## Important APIs/Data Structures
- Key functions: `bcm47xx_machine_restart()`, `bcm47xx_machine_halt()`, `bcm47xx_register_ssb()`, `bcm47xx_register_bcma()`, `plat_mem_setup()`, `bcm47xx_setup_device()`, `bcm47xx_bus_setup()`, `bcm47xx_cpu_fixes()`, `bcm47xx_register_bus_complete()`
- Data structures/types: `union bcm47xx_bus`, `enum bcm47xx_bus_type`, `struct ssb_mipscore`, `struct ssb_serial_port`, `struct cpuinfo_mips`, `struct device`
- Exported symbols: `bcm47xx_bus`, `bcm47xx_bus_type`

## Control Flow
`plat_mem_setup()` selects SSB vs BCMA registration, installs reboot/poweroff callbacks, and triggers board naming. `bcm47xx_bus_setup()` creates or names the SoC device and finishes board detection. `bcm47xx_register_bus_complete()` is the late-init leg that registers the bus/device and then invokes button, LED, and workaround helpers.

## Dependencies
- Headers: `"bcm47xx_private.h"`, `<linux/bcm47xx_sprom.h>`, `<linux/export.h>`, `<linux/types.h>`, `<linux/ethtool.h>`, `<linux/phy.h>`, `<linux/phy_fixed.h>`, `<linux/ssb/ssb.h>`, `<linux/ssb/ssb_embedded.h>`, `<linux/bcma/bcma_soc.h>`, `<asm/bmips.h>`, `<asm/bootinfo.h>`
- Representative call dependencies: `bcm47xx_machine_restart()` -> `pr_alert()`, `local_irq_disable()`, `write_c0_diag4()`, `ssb_watchdog_timer_set()`, `__volatile__()`, `bcma_chipco_watchdog_timer_set()`; `bcm47xx_machine_halt()` -> `local_irq_disable()`, `ssb_watchdog_timer_set()`, `bcma_chipco_watchdog_timer_set()`, `cpu_relax()`; `bcm47xx_register_ssb()` -> `ssb_bus_host_soc_register()`, `panic()`, `bus()`, `bcm47xx_nvram_getenv()`, `strstr()`, `pr_debug()`; `bcm47xx_register_bcma()` -> `bcma_host_soc_register()`, `panic()`, `bus()`

## Integration Points
Exports `bcm47xx_bus` and `bcm47xx_bus_type` for sibling files. It is the coordination point for PROM, IRQ, timer, button, LED, and workaround support.

## Risks
- Unsupported hardware IDs or malformed boot state can hard-stop boot because this file uses `panic()` in some failure paths.
- The code writes architecture or SoC control registers directly, so ordering and constant correctness are critical.
- It trusts firmware- or flash-supplied metadata, so corrupt boot data can mis-size memory or mis-describe the board.

## Test/Build Signals
- Boot signal: this file participates in init sequencing via `arch_initcall(bcm47xx_cpu_fixes)`, `device_initcall(bcm47xx_register_bus_complete)`.
