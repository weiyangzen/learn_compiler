# Research: sources/linux/sound/pci/intel8x0.c

## Purpose

`intel8x0.c` is the ALSA PCI driver for Intel ICH-family AC'97 audio controllers and compatible SiS, NVIDIA nForce, AMD, and ALi M5455 devices. It handles PCI probing, AC'97 codec access, bus-master DMA descriptor rings, PCM stream creation, mixer setup and quirks, interrupt processing, suspend/resume, clock measurement, and proc diagnostics.

## Important APIs/Data Structures

- Module parameters control card index/id, AC'97 clock, codec quirks, semaphore/IRQ workarounds, Xbox detection, S/PDIF routing, and VM pointer optimization.
- Register definitions cover ICH busmaster blocks, global control/status, SDM, ALi-specific registers, interrupt masks, and AC-link reset bits.
- `struct ichdev` tracks one DMA engine: register offset, BDL address, runtime buffer geometry, position, LVI/CIV state, interrupt mask, ALi slot, associated AC'97 PCM, and open/prepared/suspend state.
- `struct intel8x0` stores PCI/card state, mapped register windows, PCM devices, AC'97 bus/codecs, codec ready bits, spinlock, BDL allocation, feature flags, and interrupt masks.
- PCI ID table `snd_intel8x0_ids[]` maps many controller IDs to `DEVICE_*` variants.
- PCM ops cover playback, capture, mic, mic2, capture2, S/PDIF, and ALi-specific trigger variants.
- `ac97_pcm_defs[]`, `ac97_quirks[]`, `intel_pcms[]`, `nforce_pcms[]`, and `ali_pcms[]` describe codec slot assignment and ALSA PCM device creation.

## Control Flow

PCI probe creates an ALSA card, chooses a driver/short name, sets default workarounds, and calls `snd_intel8x0_init()`. Initialization enables PCI, maps AC'97 and busmaster BARs, initializes `ichdev` register offsets and interrupt masks for the device variant, allocates aligned buffer descriptor lists, determines codec-ready bits, resets the AC-link/controller, requests the shared IRQ, and installs card cleanup.

`snd_intel8x0_mixer()` creates the AC'97 bus with standard or ALi codec accessors, detects available codecs and SDIN mapping, applies hardware quirks, assigns AC'97 PCM slot definitions, records per-stream `ac97_pcm` pointers, enables ICH4 SDIN steering and S/PDIF routing when needed, and records multichannel/double-rate/20-bit capabilities. `snd_intel8x0_pcm()` then creates ALSA PCM devices according to the device-family table and available AC'97 PCMs.

PCM open stores an `ichdev` in runtime private data and applies rate/channel constraints. `hw_params` opens the AC'97 PCM slots. `prepare` stores DMA buffer geometry, configures multichannel output registers, and fills the cyclic BDL. `trigger` starts/stops/pauses the busmaster engine, using a separate ALi flow when needed. Interrupts read global status, call `snd_intel8x0_update()` for active engines, advance software position/LVI/BDL entries, and notify ALSA periods.

Suspend powers down codecs and releases the IRQ; resume reinitializes hardware, reacquires the IRQ, restores ICH4 SDM/S/PDIF routing, resumes codecs, and restores suspended stream BDL/LVI/CIV state. Optional clock measurement runs a temporary playback DMA to tune AC'97 bus clock unless a known quirk or module option supplies it.

## Dependencies

The file depends on PCI, I/O memory accessors, IRQs, DMA buffers, ALSA core/PCM/AC'97/info/initval APIs, AC'97 quirk/tuning infrastructure, kernel delay/timing helpers, spinlocks, power management, and PCI quirk helpers.

## Integration Points

The PCI driver is registered through `module_pci_driver(intel8x0_driver)`. ALSA integration occurs through `snd_devm_card_new()`, `snd_ac97_bus()`, `snd_ac97_mixer()`, `snd_ac97_pcm_assign()`, `snd_pcm_new()`, channel-map controls, and `/proc/asound/.../intel8x0` diagnostics. Power management is wired through `intel8x0_pm`.

## Risks

Hardware variation is large: ICH, ICH4, SiS, nForce, and ALi differ in BAR layout, interrupt bits, codec access, multichannel registers, and pointer units. Busy-wait loops for DMA stop/reset and semaphore waits can hang if hardware never reaches the expected state. AC'97 clock measurement temporarily runs DMA and can produce wrong tuning on unreliable hardware, so VM and allow-list paths matter. BDL/LVI/CIV accounting must stay consistent or ALSA period notifications and pointers drift. Quirk tables are broad and regressions can affect old machines.

## Test/Build Signals

Build signals include successful compilation with ALSA AC'97, PCM, PCI, and PM support. Runtime signals include PCI probe/register success, detected codec names, correct playback/capture/mic/S/PDIF PCM devices by hardware family, stable period interrupts, sane `/proc` global status, successful suspend/resume with active streams, correct multichannel routing, and no semaphore/read-timeout floods during mixer access.
