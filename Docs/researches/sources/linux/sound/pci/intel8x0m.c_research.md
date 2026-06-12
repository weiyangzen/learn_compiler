# Research: sources/linux/sound/pci/intel8x0m.c

## Purpose

`intel8x0m.c` is the ALSA PCI modem driver for Intel ICH-family AC'97 modem controllers and compatible SiS/NVIDIA/AMD devices. It is derived from the audio driver but narrows the surface to AC'97 modem codec access and one mono modem playback/capture PCM device.

## Important APIs/Data Structures

- Module parameters configure card index/id and optional AC'97 clock.
- Register definitions cover modem busmaster offsets, global control/status, codec semaphore, modem interrupt bits, and DMA control bits.
- `struct ichdev` tracks the modem input or output DMA engine, including BDL state, runtime buffer geometry, software position, interrupt mask, and associated modem AC'97 codec.
- `struct intel8x0m` stores controller type, PCI/card pointers, mapped registers, two `ichdev` entries, one AC'97 bus/codec, spinlock, BDL allocation, interrupt masks, and position shift.
- `snd_intel8x0m_ids[]` maps modem PCI IDs to controller variants.
- PCM ops expose a `SNDRV_PCM_CLASS_MODEM` device with mono S16_LE at constrained modem rates.

## Control Flow

PCI probe creates an ALSA card named `ICH-MODEM`, chooses a short name from the PCI ID table, initializes hardware through `snd_intel8x0m_init()`, creates the modem AC'97 mixer/bus, creates the modem PCM device, installs proc diagnostics, registers the card, and stores drvdata.

Hardware init enables PCI, maps AC'97 and busmaster BARs, initializes two DMA engines for modem input/output, allocates BDL memory, resets the AC-link, waits for codec ready status, clears semaphores, initializes BDL base registers, and requests the IRQ. Mixer setup creates an AC'97 bus with modem codec read/write callbacks, chooses primary or secondary codec from global status, creates the codec with `AC97_SCAP_SKIP_AUDIO`, and attaches it to both modem `ichdev` entries when `ac97_is_modem()` succeeds.

PCM open installs rate constraints `{8000, 9600, 12000, 16000}` and stores the selected `ichdev`. Prepare programs AC'97 `AC97_LINE1_RATE` and `AC97_LINE1_LEVEL`, then fills the cyclic BDL. Trigger starts/stops/pauses the busmaster engine. Interrupt handling advances LVI/CIV/position, refreshes BDL entries, acknowledges hardware status, and calls `snd_pcm_period_elapsed()` when the software ack counter reaches zero.

Suspend powers down the modem codec and releases the IRQ. Resume reacquires the IRQ, reinitializes the controller, resumes the codec, and returns the ALSA card to D0.

## Dependencies

The file depends on PCI, IRQs, I/O accessors, ALSA core/PCM/AC'97/info/initval APIs, DMA buffer allocation, kernel delay/timing helpers, spinlocks, and simple device PM operations.

## Integration Points

It registers as a PCI driver through `module_pci_driver(intel8x0m_driver)`. ALSA integration uses `snd_devm_card_new()`, `snd_ac97_bus()`, `snd_ac97_mixer()`, `snd_pcm_new()`, managed PCM buffers, and `/proc/asound/.../intel8x0m`. Modem users identify the PCM via `SNDRV_PCM_CLASS_MODEM`.

## Risks

The code assumes a modem codec is primary or secondary, not tertiary, and only wires one codec. It has some disabled ALi scaffolding but does not expose the ALi path in the PCI table. Like the audio driver, it uses hardware busy waits for DMA stop and semaphore readiness. If `ac97_is_modem()` fails, PCM setup may lack codec pointers. Pointer units differ for SiS versus other devices, so `pcm_pos_shift` is critical.

## Test/Build Signals

Build signals include successful compilation with ALSA AC'97 modem support and PCI PM. Runtime signals include modem PCI ID match, AC'97 modem codec detection, one modem PCM with playback/capture substreams, accepted modem sample rates only, working interrupts/period elapsed callbacks, valid `/proc` global status output, and successful suspend/resume without losing codec access.
