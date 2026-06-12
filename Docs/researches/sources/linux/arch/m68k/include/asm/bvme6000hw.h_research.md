# Research: sources/linux/arch/m68k/include/asm/bvme6000hw.h

## Purpose
This header is the hardware map for the BVME6000 platform, covering PIT, RTC, Ethernet, SCSI, SCC, configuration switches, IRQ numbering, and address-control registers.

## Important APIs/Data Structures
The main structures are `PitRegs_t` and `RtcRegs_t`, both padded to match sparse MMIO layouts. Key access points include `bvmepit`, `config_reg_ptr`, and the `bvme_acr_*` register macros. Important constants define device base addresses, interrupt IDs such as `BVME_IRQ_TIMER`, `BVME_IRQ_I596`, `BVME_IRQ_SCSI`, and SCC IRQ ranges, plus board-switch bits like `BVME_CONFIG_SW1`.

## Control Flow
There are no functions. Platform and driver code read board switches, program the PIT/RTC/MMU mapping registers, and route interrupts using the exported constants and MMIO register overlays.

## Dependencies
The file depends on `asm/irq.h` for IRQ base values and on board-support code that understands the MVME/BVME memory map.

## Integration Points
It integrates with BVME6000 machine init, clock/timer code, SCC serial support, network and SCSI drivers, and any VME or board-configuration logic using the address-control registers.

## Risks
The padded struct layouts are easy to break if edited casually. Because most registers are hard-coded physical addresses, any misunderstanding of byte lanes or access width will affect real hardware directly.

## Test/Build Signals
Build signals are successful inclusion by BVME6000 platform code. Runtime signals are correct PIT/RTC operation, interrupt routing, and stable Ethernet/SCSI bring-up.
