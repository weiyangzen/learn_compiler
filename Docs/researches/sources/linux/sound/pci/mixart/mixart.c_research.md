# Research: sources/linux/sound/pci/mixart/mixart.c

## Purpose
This is the main ALSA/PCI implementation for Digigram miXart cards. It owns module parameters, PCI probing/removal, ALSA card and PCM registration, pipe and stream lifecycle, sample-rate and clock setup, PCM callbacks, proc entries, DMA buffer-table allocation, and cleanup around the firmware/mailbox/mixer helper files.

## Important APIs and Data Structures
The PCI driver is `mixart_driver`, matched by `snd_mixart_ids` and registered with `module_pci_driver()`. Per-device state is `struct mixart_mgr`, while each ALSA card uses `struct snd_mixart`. PCM operations are `snd_mixart_playback_ops` and `snd_mixart_capture_ops`.

The important internal APIs are `snd_mixart_add_ref_pipe()`, `snd_mixart_kill_ref_pipe()`, `mixart_set_pipe_state()`, `mixart_set_clock()`, `mixart_set_stream_state()`, `mixart_set_format()`, and `snd_mixart_create_pcm()`. These functions translate ALSA stream operations into miXart firmware messages declared in `mixart_core.h`.

The driver uses `mixart_bufferinfo` and `mixart_flowinfo` arrays allocated as DMA buffers. Each stream gets a flow entry and buffer entry with a `buffer_id` encoding card number, PCM type, playback/capture, and substream number for later timer notifications.

## Control Flow
`snd_mixart_probe()` enables PCI, sets 32-bit DMA, allocates a `mixart_mgr`, maps BAR0/BAR1, requests a threaded IRQ, initializes mailbox locks and wait queues, creates four ALSA cards, registers proc files on chip 0, allocates flow and buffer tables, and calls `snd_mixart_setup_firmware()`. Firmware setup later calls back into `snd_mixart_create_pcm()` and `snd_mixart_create_mixer()` after the embedded side is ready.

PCM open chooses analog or digital capabilities, claims a free `mixart_stream`, creates or references an input/output pipe, starts the pipe, sets runtime constraints, and applies a global sample-rate restriction if another stream is already open. `hw_params` updates mixer stream levels, sends format parameters to firmware, and writes DMA address/length into the shared buffer table. `prepare` synchronizes outstanding nonblocking events, records the sample rate on the first stream, and sets the pipe clock. `trigger` sends nonblocking start/stop stage messages and updates stream status. Interrupt-side timer notifications in `mixart_core.c` update the period counters consumed by `snd_mixart_stream_pointer()`.

Close releases the global sample-rate reference, kills the pipe reference, and resets stream state. Removal and error unwind go through `snd_mixart_free()`, which frees cards, stops mailbox interrupts, resets loaded firmware, unmaps BARs, releases DMA buffers, disables PCI, and frees the manager.

## Dependencies
This file depends on Linux PCI, interrupt, DMA mapping, module, mutex, slab, and ALSA core/control/PCM/info APIs. It includes `mixart.h` for shared state, `mixart_hwdep.h` for BAR/register access and firmware setup, `mixart_core.h` for message structures and mailbox calls, and `mixart_mixer.h` for mixer creation and stream-level updates.

## Integration Points
It is the central integration point for the miXart cluster. `mixart_hwdep.c` performs firmware loading and hardware enumeration before calling the PCM and mixer creation functions here. `mixart_core.c` supplies blocking/nonblocking message transport and IRQ period notification. `mixart_mixer.c` updates analog/digital levels during `hw_params` and creates ALSA controls. ALSA calls the PCM operations registered here, and `/proc/asound` readers can inspect board info and raw BAR data.

## Risks
The driver assumes one global sample rate across open streams and mutates runtime rate bounds on later opens; races are mitigated by `setup_mutex` but behavior is restrictive. `snd_mixart_add_ref_pipe()` allocates firmware pipes lazily and uses hard-coded stream counts, channel count, latency, and flow-entry math, so off-by-one errors would break notifications. `mixart_set_pipe_state()` requires strict pipe states and waits for firmware notifications with a short timeout. Proc BAR reads expose raw device memory and rely on caller offsets being valid. Initial probe registers cards before firmware-created PCM devices are installed, then registers them again after firmware setup, which is unusual and must remain compatible with ALSA core expectations.

## Test and Build Signals
Build signals include successful linkage with `mixart_core.o`, `mixart_hwdep.o`, and `mixart_mixer.o`. Runtime signals include PCI probe success, four ALSA cards named Digigram miXart, firmware setup completion, analog PCM creation on all cards, digital PCM creation only when AES daughterboard is detected, successful PCM open/prepare/trigger/period callbacks, and proc `board_info` showing board type and load metrics after ELF firmware is running.
