# Research: sources/linux/sound/ppc/pmac.c

## Purpose
This file is the common PowerMac onboard-audio engine. It detects supported hardware from Open Firmware, maps MMIO and DBDMA resources, creates ALSA PCM devices, drives playback/capture DMA, handles control and DMA interrupts, manages automute controls, supports PCM-based beep DMA, and implements suspend/resume helpers.

## Important APIs/Data Structures
- `snd_pmac_new()` allocates and initializes `struct snd_pmac`, detects hardware, allocates DBDMA command rings, maps resources, requests IRQs, enables sound hardware, resets DBDMA, and registers a low-level ALSA device.
- `snd_pmac_pcm_new()` creates playback and optional capture PCM streams and installs `snd_pmac_playback_ops` and `snd_pmac_capture_ops`.
- `struct pmac_stream` stores each stream's DBDMA command ring, DMA registers, runtime constraints, period state, and active substream.
- `snd_pmac_pcm_prepare()`, `snd_pmac_pcm_trigger()`, and `snd_pmac_pcm_pointer()` implement ALSA PCM callbacks.
- `snd_pmac_suspend()` and `snd_pmac_resume()` coordinate power management with codec callbacks and IRQ enablement.

## Control Flow
Detection verifies a PowerMac machine, finds `awacs`, `davbus`, or `i2s-a` nodes, rejects newer `layout-id` systems handled by snd-aoa, selects a model based on sound-node compatibility, finds the macio PCI device for DMA, detects byte-swap limitations, and computes supported rates. New-device setup allocates command buffers, reserves and maps MMIO resources, requests control/TX/RX IRQs, enables the sound feature, applies PowerBook-specific input latches, resets DMA, and returns the chip. PCM prepare builds a circular DBDMA command list over ALSA buffer periods, updates duplex constraints, and programs format/rate. Trigger starts or stops DBDMA and updates command words. DMA IRQs walk completed periods, handle `DEAD` transfers through an emergency command block, and notify ALSA.

## Dependencies
The file depends on PowerMac Open Firmware APIs, macio/PCI discovery, DBDMA registers and commands, MMIO helpers, ALSA PCM/control APIs, DMA mapping, platform feature calls, and codec callbacks declared in `pmac.h` and implemented by AWACS/Burgundy/DACA/Tumbler files.

## Integration Points
`powermac.c` calls `snd_pmac_new()` and then dispatches to model-specific codec initialization. Codec files populate callbacks such as `set_format`, `update_automute`, `detect_headphone`, `suspend`, and `resume`. `beep.c` uses the exported beep DMA helpers. ALSA user space interacts through the PCM device and automute/headphone controls created here.

## Risks
The hardware detection path relies on legacy device-tree names and properties. DMA period handling is low-level and includes special recovery for `DEAD` DBDMA status, so regressions can hang or underrun playback. `emergency_dbdma` and `emergency_in_use` are global, which assumes only one effective PMAC device. Resource cleanup must handle partially initialized mappings and IRQs. Duplex constraints are manually mirrored between streams and the stricter runtime rules are disabled under `#if 0`.

## Test/Build Signals
Build signals require PPC PowerMac, ALSA PCM, DBDMA, OF, and PCI support. Runtime signals include successful model detection, resource/IRQ acquisition, playback and capture at advertised rates/formats, period interrupts, no persistent DBDMA `DEAD` loops, working automute/headphone controls, beep coexistence with PCM, and suspend/resume restoring DMA and codec state.
