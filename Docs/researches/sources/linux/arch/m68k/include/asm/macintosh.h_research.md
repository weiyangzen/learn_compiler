# Research: sources/linux/arch/m68k/include/asm/macintosh.h

## Purpose
Collects the main Macintosh platform interface for Mac68k, covering reset/power, IRQ entry points, PRAM access, model taxonomy, and bootloader-provided hardware description.

## Important APIs/Data Structures
- Exports core functions `mac_reset()`, `mac_poweroff()`, `mac_init_IRQ()`, `mac_irq_enable()`, `mac_irq_disable()`, and PRAM accessors.
- Defines `struct mac_model` and many enumerations for ADB, VIA, SCSI, IDE, SCC, Ethernet, expansion, and floppy controller families.
- Defines `struct mac_booter_data` and exports `macintosh_config` plus `mac_bi_data`.

## Control Flow
- Boot code populates `mac_bi_data` and selects `macintosh_config`.
- Generic and driver code then branch on the model taxonomy to choose ADB, SCSI, IDE, floppy, and interrupt implementations.

## Dependencies
- Includes `linux/seq_file.h`, `linux/interrupt.h`, `linux/irq.h`, and `asm/bootinfo-mac.h`.

## Integration Points
- Central header tying together Mac68k board detection, PRAM, IRQ routing, and subsystem selection.
- Works closely with `mac_via.h`, `mac_oss.h`, `mac_psc.h`, `mac_iop.h`, and `macints.h`.

## Risks
- The model table drives many subsystem choices; incorrect identification cascades into multiple wrong driver selections.
- The taxonomy is legacy and hardware-specific, so adding or revising entries requires wide review.

## Test/Build Signals
- Build signal is successful Mac68k platform and device-driver compilation.
- Runtime validation includes correct model reporting, PRAM access, reset/poweroff behavior, and subsystem selection by machine type.
