# Research: sources/linux/include/sound/emu10k1.h

## Purpose
This is the central private kernel header for the EMU10K1/EMU10K2/SB Live/Audigy family driver. It defines PCI/MMIO register constants, bit-field helpers, EMU1010 FPGA routing maps, chip capability descriptors, PCM/voice/FX/DSP/MIDI/device state structures, and exported driver operations.

## Important APIs/Data Structures
Important macro families include page/DMA sizing, `SUB_REG*` bit-field composition, register helpers `REG_*`, PCI function registers (`PTR`, `DATA`, `IPR`, `INTE`, `HCFG`, AC97, P16V), per-channel voice/cache registers, S/PDIF status fields, FX8010 microcode bases, EMU1010 FPGA registers, and EMU1010 source/destination routing IDs. Core structs include `snd_emu10k1_voice`, `snd_emu10k1_pcm`, `snd_emu10k1_pcm_mixer`, `snd_emu10k1_memblk`, `snd_emu10k1_fx8010*`, `snd_emu10k1_midi`, `snd_emu_chip_details`, `snd_emu1010`, and the top-level `snd_emu10k1`. Exported functions cover card creation, PCM devices, mixer/timer/FX8010 setup, interrupts, register I/O, FPGA access, firmware loading, memory allocation, voice allocation, MIDI, proc, suspend/resume, and FX IRQ handlers.

## Control Flow
Driver flow begins with `snd_emu10k1_create()`, capability detection, DMA/memory setup, AC97/FPGA initialization, PCM/mixer/timer/synth registration, and interrupt installation. Playback/capture allocates voices or DMA buffers, programs pointer registers, enables interrupts, and services loop/half-loop/capture events in `snd_emu10k1_interrupt()`. EMU1010 cards additionally route FPGA sources to destinations and update clocking through HANA/Mana registers.

## Dependencies
The header includes ALSA PCM, rawmidi, hwdep, AC97, util memory, indirect PCM, timer, firmware, interrupt, mutex, I/O, and UAPI EMU10K1 headers. It depends on PCI device state, Linux locking, firmware loading, and ALSA card/control/PCM/sequencer infrastructure.

## Integration Points
All EMU10K1 driver compilation units share this header for register access and common state. It integrates PCI probe/remove, ALSA PCM devices, raw MIDI UARTs, AC97 codecs, FX8010 DSP controls and PCM, wavetable synth support, E-MU FPGA routing, firmware loading, suspend/resume, and proc diagnostics.

## Risks
This header encodes many low-level hardware contracts and card-specific differences. Wrong bit masks, address modes, DMA masks, cache/page-table handling, or voice interrupt operations can produce data corruption, lockups, or broken audio. Several comments warn against legacy emulation bits or destructive registers, and EMU1010 routing differs across board generations and sample-rate modes.

## Test/Build Signals
Build signals include successful compilation of all EMU10K1/Audigy/EMU1010 driver objects and synth users. Runtime signals include PCI probe, IRQ handling without storms, PCM playback/capture on AC97/EFX/P16V paths, MIDI I/O, FX8010 control/PCM operation, S/PDIF channel status, EMU1010 firmware/clock/routing, suspend/resume restoration, and memory/voice allocation under load.
