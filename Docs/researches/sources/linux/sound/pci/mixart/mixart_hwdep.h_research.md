# Research: sources/linux/sound/pci/mixart/mixart_hwdep.h

## Purpose
This header defines low-level miXart hardware access helpers, BAR address macros, firmware loader pseudo-register offsets, mailbox FIFO memory layout, interrupt register offsets and masks, daughterboard type constants, and the firmware setup prototype.

## Important APIs and Data Structures
The endian helpers `readl_be`, `writel_be`, `readl_le`, and `writel_le` abstract raw MMIO endian conversions when the architecture does not already provide them. `MIXART_MEM(mgr, x)` addresses BAR0 device memory, while `MIXART_REG(mgr, x)` addresses BAR1 registers.

Important constants describe BAR sizes, pseudo-registers for board number, performance counters, motherboard Xilinx status/base/size, ELF status, daughterboard presence/type/base/size/status, the flow-table pointer, inbound/outbound mailbox head/tail/free stacks, message frame layout, interrupt mask/status/doorbell registers, reset register, and interrupt mask values.

The only declared function is `snd_mixart_setup_firmware(struct mixart_mgr *mgr)`.

## Control Flow
This header has no runtime flow. It provides the addresses used by firmware loading, mailbox initialization, message frame posting, interrupt handling, proc BAR reads, and board reset.

## Dependencies
It includes ALSA hwdep declarations but primarily depends on Linux MMIO, endian conversion, and the `mixart_mgr` structure from `mixart.h`. The macros assume `mgr->mem[0].virt` and `mgr->mem[1].virt` have been ioremapped.

## Integration Points
`mixart_hwdep.c` uses pseudo-register and firmware constants. `mixart_core.c` uses mailbox and interrupt offsets. `mixart.c` uses BAR sizes and MMIO macros for proc reads and cleanup/reset paths. The daughterboard constants decide whether digital PCM and AES mixer controls are created.

## Risks
Incorrect BAR mapping or endian helper use would corrupt firmware communication. The mailbox stack offsets and frame sizes are hardware ABI constants; changes must match firmware. The reset register is exposed as a simple write macro path, so accidental calls can reset loaded firmware and active streams.

## Test and Build Signals
Build signals include successful compilation of all miXart files with these constants. Runtime signals include valid firmware pseudo-register polling, working mailbox FIFO movement, interrupt mask/unmask behavior, and correct daughterboard detection from the type register.
