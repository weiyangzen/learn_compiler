# Research: sources/linux/sound/pci/emu10k1/emu10k1x.c

## Purpose

`emu10k1x.c` is the standalone ALSA PCI driver for the Dell OEM EMU10K1X/Sound Blaster Live variant identified by Creative PCI device `0x0006`. It implements the whole device stack in one file: PCI probe, register access, fixed-rate PCM playback and capture, AC97 mixer attachment, S/PDIF controls, MPU-401 UART MIDI, proc register diagnostics, interrupt handling, and final module registration.

## Important APIs/Data Structures

- Module parameters `index`, `id`, and `enable` select ALSA card numbering and activation.
- Register macros define the EMU10K1X I/O window: pointer/data access through `PTR`/`DATA`, interrupt state through `IPR`/`INTE`, host config through `HCFG`, AC97 ports, playback/capture DMA registers, routing, S/PDIF channel-status registers, and MIDI UART registers.
- `struct emu10k1x` is the top-level device state. It stores the ALSA card, PCI device, I/O base, IRQ, revision/model IDs, AC97 codec, PCM object, three playback voices, one capture voice, cached S/PDIF status words, a small DMA table buffer, and one `struct emu10k1x_midi`.
- `struct emu10k1x_voice` binds a hardware playback/capture voice number to the active `struct emu10k1x_pcm`.
- `struct emu10k1x_pcm` is per-substream runtime state with the substream pointer, selected voice, and running flag.
- `struct emu10k1x_midi` tracks rawmidi substreams, mode bits, locks, interrupt masks, port base, pending bits, and the interrupt callback.
- ALSA callbacks are grouped in `snd_emu10k1x_playback_ops`, `snd_emu10k1x_capture_ops`, `snd_emu10k1x_midi_output`, and `snd_emu10k1x_midi_input`.

## Control Flow

Probe enters `snd_emu10k1x_probe()`, which wraps `__snd_emu10k1x_probe()` in ALSA's card-free-on-error helper. The real probe checks the module card slot, allocates `struct snd_card` with private `struct emu10k1x`, calls `snd_emu10k1x_create()` for PCI enablement and hardware initialization, creates three PCM devices, attaches AC97, adds mixer controls, creates the rawmidi device, registers proc diagnostics, names the card, registers it, and stores the card in PCI drvdata.

`snd_emu10k1x_create()` enables the PCI function, enforces a 28-bit coherent DMA mask, requests BAR regions and a shared IRQ, allocates a 4 KiB managed DMA buffer for playback period descriptor lists, initializes voice state, sets default S/PDIF status words, disables S/PDIF routing by default, selects analog GPIO routing, and enables audio in `HCFG`. `snd_emu10k1x_free()` stops all triggers, disables interrupts, and locks/disables audio on card teardown.

Playback open allocates `struct emu10k1x_pcm`, installs fixed 48 kHz stereo S16_LE hardware constraints, and uses the PCM runtime private-free hook for cleanup. `hw_params` binds the substream to playback voice 0, 1, or 2 according to the PCM device number. `prepare` writes a period descriptor list into the shared DMA table and programs the hardware playback list, list size, pointer, DMA address, and period size registers. Trigger start enables loop or half-loop interrupts and sets the trigger bit; trigger stop clears the running flag, disables interrupts, and clears the trigger bit. The pointer callback combines the hardware list pointer and period-local playback pointer and wraps it against the ALSA buffer size.

Capture is similar but exposes only one capture stream on PCM device 0. `hw_params` rejects a second active capture user with `-EBUSY`; `prepare` programs the capture DMA address, buffer size, and pointer; trigger toggles capture interrupts and `TRIGGER_CAPTURE`; pointer reads `CAPTURE_POINTER`.

The IRQ handler reads `IPR`, ignores unrelated shared IRQs, dispatches capture and each playback voice to `snd_pcm_period_elapsed()` when the voice is active, disables stale interrupt sources for inactive voices, dispatches MIDI status to the MIDI callback, and acknowledges the pending bits by writing them back to `IPR`.

MIDI open transitions the UART through `MPU401_RESET` and `MPU401_ENTER_UART` when the first input or output side opens. Triggers enable RX/TX interrupts, and output trigger opportunistically writes up to four bytes before relying on TX-empty interrupts. The interrupt path receives one byte when RX is pending and transmits one byte when TX is ready, disabling TX interrupts when no more rawmidi data is available.

## Dependencies

The file depends on Linux PCI, interrupt, DMA, I/O port, module parameter, and spinlock primitives. ALSA dependencies include card allocation/registration, PCM core, AC97 bus and mixer APIs, control APIs, rawmidi APIs, proc/info support, channel-map controls, DMA buffer helpers, and standard PCM runtime helpers. It is built as `snd-emu10k1x.o` when `CONFIG_SND_EMU10K1X` selects it in the local Makefile.

## Integration Points

The driver registers a PCI driver through `module_pci_driver(emu10k1x_driver)` and exposes ALSA PCM devices named `EMU10K1X Front`, `EMU10K1X Rear`, and `EMU10K1X Center/LFE`. Device 0 has playback and capture; devices 1 and 2 are playback-only with rear and center/LFE channel maps. AC97 integration creates the analog mixer. ALSA controls expose an analog/digital output jack switch plus three IEC958 playback default/mask controls backed by `SPCS0..2`. Proc integration creates `emu10k1x_regs`, which can dump and write indexed registers. Raw MIDI integration exposes `EMU10K1X MPU-401 (UART)`.

## Risks

The driver programs low-level DMA descriptors and MMIO/indexed registers directly; wrong period sizes, descriptor list sizes, or pointer math can cause underruns, bad period notifications, or DMA outside the intended buffer. Playback voice allocation is tied to the PCM device number and has no dynamic arbitration, so device numbering is part of the hardware contract. Interrupt masking must stay aligned with `IPR`/`INTE` bit shifts for the three playback channels, capture channel, and MIDI. The proc write hook can modify most indexed registers and is useful for diagnostics but risky on live hardware. S/PDIF and analog routing writes touch `SPDIF_SELECT`, `ROUTING`, and GPIO together; partial changes can mute or misroute outputs. MIDI command waits are busy loops with timeout diagnostics, so hardware that does not acknowledge reset/UART mode can fail open.

## Test/Build Signals

Build signals include successful compilation of `snd-emu10k1x.o` with `CONFIG_SND_EMU10K1X`, including ALSA AC97, PCM, rawmidi, and proc support. Runtime signals include successful PCI probe for Creative `0x0006`, 28-bit DMA mask setup, IRQ registration, ALSA card registration as `EMU10K1X`, working 48 kHz S16_LE playback on all three PCM devices, capture on device 0, correct period interrupts for two-period and multi-period playback, functioning AC97 controls, S/PDIF status control updates, analog/digital jack switching, raw MIDI input/output, and a useful `emu10k1x_regs` proc dump without IRQ storms.
