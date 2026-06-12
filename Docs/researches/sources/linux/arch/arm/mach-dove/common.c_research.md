# Research: sources/linux/arch/arm/mach-dove/common.c

## Purpose
This source file implements interrupt routing or irqchip integration for `mach-dove`.

## Important APIs/Data Structures
Primary routines: `dove_map_io`, `dove_clk_init`, `dove_ehci0_init`, `dove_ehci1_init`, `dove_ge00_init`, `dove_rtc_init`, `dove_sata_init`, `dove_uart0_init`, `dove_uart1_init`, `dove_uart2_init`, and 15 more..
Named data structures: `clk`.
Notable constants/macros: `DOVE_MBUS_PCIE0_MEM_TARGET`, `DOVE_MBUS_PCIE0_MEM_ATTR`, `DOVE_MBUS_PCIE0_IO_TARGET`, `DOVE_MBUS_PCIE0_IO_ATTR`, `DOVE_MBUS_PCIE1_MEM_TARGET`, `DOVE_MBUS_PCIE1_MEM_ATTR`, `DOVE_MBUS_PCIE1_IO_TARGET`, `DOVE_MBUS_PCIE1_IO_ATTR`, `DOVE_MBUS_CESA_TARGET`, `DOVE_MBUS_CESA_ATTR`, `DOVE_MBUS_BOOTROM_TARGET`, `DOVE_MBUS_BOOTROM_ATTR`, and 2 more..

## Control Flow
Runtime flow starts from an interrupt entry or irqdomain callback, decodes hardware status or firmware specifiers, maps them into Linux IRQ abstractions, and then chains handling into the parent or local interrupt logic.

## Dependencies
Direct code dependencies: `linux/clk-provider.h`, `linux/dma-mapping.h`, `linux/init.h`, `linux/io.h`, `linux/platform_data/dma-mv_xor.h`, `linux/platform_data/usb-ehci-orion.h`, `linux/platform_device.h`, `linux/soc/dove/pmu.h`, `asm/hardware/cache-tauros2.h`, `asm/mach/arch.h`, `asm/mach/map.h`, `asm/mach/time.h`, and 6 more..
The file also depends on generic ARM machine infrastructure and sibling `mach-dove` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `dove_map_io`, `dove_clk_init`, `dove_ehci0_init`, `dove_ehci1_init`, `dove_ge00_init`, `dove_rtc_init`, `dove_sata_init`, `dove_uart0_init`, and 17 more. when those symbols are referenced from other files or callback tables.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.
- Host bridge setup must match hardware windows and interrupt routing exactly or device enumeration and BAR access will malfunction.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Runtime signal: most of this code executes during early boot or board bring-up, so validation usually comes from successful kernel start-up on matching hardware or DTs.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
