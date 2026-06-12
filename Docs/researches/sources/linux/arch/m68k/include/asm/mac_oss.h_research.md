# Research: sources/linux/arch/m68k/include/asm/mac_oss.h

## Purpose
Defines the OSS chip interface used on the Macintosh IIfx in place of VIA2 for interrupt routing and power-control duties.

## Important APIs/Data Structures
- Publishes base address `OSS_BASE`, interrupt-source indexes, pending-bit masks, `OSS_POWEROFF`, and `struct mac_oss`.
- Exports `oss`, `oss_present`, `oss_register_interrupts()`, `oss_irq_enable()`, and `oss_irq_disable()`.

## Control Flow
- Platform code detects `oss_present`, accesses the `mac_oss` register block, and uses the interrupt helpers to wire OSS-managed sources into the kernel IRQ tree.

## Dependencies
- Depends on Macintosh platform probing and MMIO mapping.

## Integration Points
- Sits in the Mac68k interrupt subsystem for IIfx-specific hardware, covering NuBus, IOP, sound, SCSI, VIA1, parity, and 60 Hz signaling.
- `rom_ctrl` also provides the power-off path.

## Risks
- The IIfx-specific replacement of VIA2 means generic Mac interrupt assumptions can fail if OSS paths are not selected correctly.
- Some sources are marked unused, so code must avoid relying on undocumented bits.

## Test/Build Signals
- Build signal is successful IIfx platform support.
- Runtime validation includes IRQ enable/disable behavior, pending-bit handling, and poweroff through `rom_ctrl`.
