# Research: sources/linux/arch/arm/mach-exynos/exynos.c

## Purpose
This source file primarily registers the ARM machine descriptor `EXYNOS_DT` for "Samsung Exynos (Flattened Device Tree)" and binds platform callbacks to matching device-tree compatibles.

## Important APIs/Data Structures
Primary routines: `exynos_rev`, `exynos_sysram_init`, `exynos_init_io`, `exynos_set_delayed_reset_assertion`, `exynos_map_pmu`, `exynos_init_irq`, `exynos_dt_machine_init`, `exynos_dt_fixup`, `DT_MACHINE_START`.
Named data structures: `resource`, `map_desc`, `device_node`.
Notable constants/macros: `S3C_ADDR_BASE`, `S3C_ADDR`, `S5P_VA_CHIPID`.
Machine-descriptor hooks: `EXYNOS_DT` / "Samsung Exynos (Flattened Device Tree)".

## Control Flow
Boot flow enters through the ARM machine descriptor in this file. Generic ARM startup matches compatibles and invokes the registered callbacks such as `map_io`, `init_machine`, `init_irq`, `restart`, or `smp` at the appropriate stage.

## Dependencies
Direct code dependencies: `linux/init.h`, `linux/io.h`, `linux/of.h`, `linux/of_address.h`, `linux/of_fdt.h`, `linux/platform_device.h`, `linux/irqchip.h`, `linux/soc/samsung/exynos-regs-pmu.h`, `asm/cacheflush.h`, `asm/hardware/cache-l2x0.h`, `asm/mach/arch.h`, `asm/mach/map.h`, and 1 more..
The file also depends on generic ARM machine infrastructure and sibling `mach-exynos` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
It integrates with the ARM machine-registration path through the machine descriptor macro and the compatible strings embedded there.
Call-level integration surfaces include `exynos_rev`, `exynos_sysram_init`, `exynos_init_io`, `exynos_set_delayed_reset_assertion`, `exynos_map_pmu`, `exynos_init_irq`, `exynos_dt_machine_init`, `exynos_dt_fixup`, and 1 more. when those symbols are referenced from other files or callback tables.
Device-tree integration is explicit through OF helpers, device-node lookups, or compatible-table declarations.
Interrupt integration reaches Linux irqchip/irqdomain layers rather than standalone board code.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.
- CPU bring-up and hotplug code is race-prone because it depends on barriers, cache coherency, boot vectors, and timeout-based handshakes across cores.
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Runtime signal: most of this code executes during early boot or board bring-up, so validation usually comes from successful kernel start-up on matching hardware or DTs.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
