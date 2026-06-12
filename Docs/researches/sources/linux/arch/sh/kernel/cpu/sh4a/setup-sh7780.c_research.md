# Research: sources/linux/arch/sh/kernel/cpu/sh4a/setup-sh7780.c

## Purpose
Describes the SH7780 platform: two SCIF ports, two TMU blocks, RTC, two DMA engines, early-device handling, SoC interrupt tables, optional external IRQ/IRL modes, and a board-specific serial tweak for the SH2007 machine.

## Important APIs/Data Structures
- Device descriptors cover `scif0-1`, `tmu0-1`, RTC, and two DMA engines with separate `sh_dmae_pdata`.
- `sh7780_dmae0_channels[]` and `sh7780_dmae1_channels[]` capture the two DMAC layouts.
- `sh7780_devices[]` / `sh7780_early_devices[]` manage platform registration.
- The interrupt subsystem uses the usual `vectors[]`, `groups[]`, `mask_registers[]`, and `prio_registers[]` plus additional IRQ/IRL descriptors.

## Control Flow
`plat_early_device_setup()` first checks `mach_is_sh2007()` and, if true, clears `SCSCR_CKE1` on both serial ports before publishing the early devices. `sh7780_devices_setup()` registers the full platform list later. `plat_irq_setup()` masks external lines, selects IRL and SH-4 mode defaults, and registers the main interrupt descriptor, while `plat_irq_setup_pins()` provides board-selected IRQ/IRL reconfiguration.

## Dependencies
Depends on SH serial, DMA, timer, RTC, interrupt, and platform-machine support. The SH2007 conditional is the notable board-specific dependency in this otherwise SoC-level file.

## Integration Points
Integrates with `sh-sci`, `sh-tmu`, `sh-rtc`, the SH DMA engine, and the SH interrupt framework. The SH2007 branch is an explicit integration point between generic SH7780 support and one specific board family.

## Risks
The SH2007-specific serial change is easy to overlook and could regress board bring-up if removed or generalized incorrectly. As with sibling files, the interrupt map and DMA metadata are fully static, so maintenance errors surface only at runtime.

## Test/Build Signals
Build signal is successful SH7780 platform compilation. Runtime signals are correct early serial behavior on SH2007, successful DMA and timer probes, and verified external interrupt handling for the chosen pin mode.
