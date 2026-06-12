# Research: sources/linux/arch/sh/kernel/cpu/sh4a/setup-sh7757.c

## Purpose
Describes the SH7757 platform: serial, timer, four DMA engines, SPI/RSPI, EHCI/OHCI USB, early-device registration, a very large interrupt-controller map, and external IRQ/IRL pin-mode selection.

## Important APIs/Data Structures
- Serial and timer devices cover `scif2-4` and `tmu0`.
- `sh7757_dmae0_slaves[]` through `sh7757_dmae3_slaves[]`, `sh7757_dmae_channels[]`, and four `sh_dmae_pdata` instances model the DMAC topology.
- `sh7757_devices[]` / `sh7757_early_devices[]` manage platform publication.
- The interrupt subsystem uses extensive `vectors[]`, `mask_registers[]`, and `prio_registers[]`, plus extra descriptors for IRQ and IRL modes on both external pin banks.

## Control Flow
`plat_early_device_setup()` registers the early serial/timer subset. `sh7757_devices_setup()` registers the main device array. `plat_irq_setup()` masks external IRQ/IRL pins, forces SH-4 mode, selects IRL operation by default, and registers the main interrupt descriptor. Board code can later call `plat_irq_setup_pins()` to switch one or both pin banks into IRQ or IRL mode with optional controller-managed masking. `plat_mem_setup()` currently does nothing.

## Dependencies
Depends on SH DMA, serial, timer, USB OHCI/EHCI, and interrupt-controller subsystems, plus DMA register metadata from `<cpu/dma-register.h>` and platform constants from `<cpu/sh7757.h>`.

## Integration Points
Integrates the architecture with `sh-sci`, `sh-tmu`, multiple `sh-dma-engine` instances, SPI/RSPI drivers, and platform USB host drivers. The external interrupt mode function is also an explicit board-integration surface.

## Risks
The file hard-codes a very dense interrupt map and multiple DMA resource tables, so it is easy for maintenance drift to misroute a single vector or channel. Because pin-mode selection mutates global interrupt-controller state, boards must call `plat_irq_setup_pins()` consistently with their wiring.

## Test/Build Signals
Build signal is successful SH7757 platform compilation. Runtime signals are early console/timer operation, successful DMA/SPI/USB probe, and verified external interrupt behavior across the selected IRQ/IRL modes.
