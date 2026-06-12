# Research: sources/linux/sound/pci/emu10k1/emu10k1_main.c

## Purpose
This file implements core EMU10K1/Audigy hardware creation, initialization, shutdown, EMU1010 firmware loading, card capability matching, DMA memory setup, IRQ registration, audio enablement, and suspend/resume register save/restore helpers.

## Important APIs/Data Structures
Important functions include `snd_emu10k1_voice_init()`, `snd_emu10k1_init()`, `snd_emu10k1_done()`, `snd_emu10k1_emu1010_init()`, `snd_emu10k1_create()`, `snd_emu10k1_suspend_regs()`, `snd_emu10k1_resume_init()`, and `snd_emu10k1_resume_regs()`. Important data includes firmware names for EMU1010/HANA/docks, DAC/ADC init tables, `firmware_names`, `emu_chip_details`, page-table/silent-page allocations, `saved_regs`, and `saved_regs_audigy`.

## Control Flow
`snd_emu10k1_create()` enables the PCI device, initializes locks/lists/work, reads revision/subsystem data, matches `emu_chip_details`, configures DMA masks and I/O regions, allocates page tables, silent page, and synth memory headers, initializes card-specific ecard/CardBus/EMU1010 paths, requests IRQ, initializes S/PDIF bits and page table entries, calls `snd_emu10k1_init()`, allocates PM buffers when configured, initializes FX8010, and enables audio. EMU1010 init loads firmware, validates FPGA IDs, configures dock/optical/MIDI/clock routing, and enables FPGA IRQs. PM helpers save register arrays before suspend and restore them after hardware reinitialization.

## Dependencies
This file depends on Linux PCI, firmware, IOMMU, workqueue, mutex, delay, and memory allocation APIs; ALSA core and `<sound/emu10k1.h>`; and local headers `p16v.h`, `tina2.h`, and `p17v.h`. Many helper functions are implemented in other EMU10K1 module objects listed in the Makefile.

## Integration Points
`emu10k1.c` calls `snd_emu10k1_create()` during PCI probe and calls the PM helpers during suspend/resume. IRQ, memory, voice, PCM, mixer, FX, timer, proc, and P16V code all depend on the initialized `struct snd_emu10k1` state created here.

## Risks
Hardware initialization order is critical: DMA pages, page tables, IRQ, DSP/FX state, and firmware must align. EMU1010 firmware/dock events add asynchronous work and firmware lifetime concerns. The IOMMU workaround changes DMA allocation size, so memory consumers must tolerate widened allocations. PM save-buffer sizing must match saved register arrays.

## Test/Build Signals
Build under EMU10K1, Audigy, PM, PROC, and P16V configurations. Runtime signals include recognized card capability matching, successful firmware loads for EMU1010 variants, IRQ registration, PCM/mixer functionality after `snd_emu10k1_create()`, and suspend/resume preserving audio and FX state.
