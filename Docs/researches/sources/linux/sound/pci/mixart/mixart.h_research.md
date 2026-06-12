# Research: sources/linux/sound/pci/mixart/mixart.h

## Purpose
This header defines the shared miXart driver state used by the main, core, firmware, and mixer files. It centralizes card limits, stream and pipe status constants, notification bit layout, per-manager and per-card structures, shared DMA table formats, and exported helper prototypes.

## Important APIs and Data Structures
`struct mixart_mgr` is the physical-device manager. It owns up to four `snd_mixart` cards, the PCI device, IRQ, two mapped BARs, mailbox wait state and FIFO, locks, firmware status, board type, DMA flow/buffer tables, console-manager UID, global sample-rate tracking, and mixer mutex.

`struct snd_mixart` is one ALSA card on the shared hardware. It stores ALSA card/PCM pointers, analog and digital pipes, playback and capture stream arrays, physical I/O UIDs, and cached mixer state for analog playback/capture, digital playback/capture, and monitoring.

`struct mixart_stream` connects an ALSA substream to a pipe and stores status, PCM type, channel count, and period pointer accounting. `struct mixart_pipe` stores firmware group UID, connector UIDs, status, stream count, reference count, and monitoring usage. `struct mixart_flowinfo` and `struct mixart_bufferinfo` define the DMA-visible tables shared with firmware.

Exported APIs are `snd_mixart_create_pcm()`, `snd_mixart_add_ref_pipe()`, and `snd_mixart_kill_ref_pipe()`.

## Control Flow
The header itself has no executable flow, but it defines the state transitions used elsewhere: streams move through free/open/running/draining/pause statuses, while pipes move through undefined, stopped, running, and clock-set statuses. Buffer notification IDs are built from the bit masks in this file and later decoded by the IRQ thread.

## Dependencies
The header includes Linux interrupt and mutex declarations plus ALSA PCM declarations. It expects `u32`, `u64`, wait queues, atomics, DMA buffer, PCI, and ALSA card/PCM types to be available through included kernel headers and translation-unit includes.

## Integration Points
All miXart implementation files include this header. `mixart.c` allocates and mutates most of these structures. `mixart_core.c` reads manager mailbox fields and notification IDs. `mixart_hwdep.c` fills connector and physical I/O UIDs and firmware state. `mixart_mixer.c` reads and writes cached mixer arrays and uses pipe state to decide whether firmware level messages can be sent.

## Risks
The constants encode hardware and firmware limits: four cards, two PCM types, four playback streams, one capture stream, and a 16-entry message FIFO. Changing them would require reviewing buffer-table sizing, notification encoding, firmware message sizes, and mixer control counts. `buffer_address` is a `u32`, matching the driver's 32-bit DMA mask; using wider DMA without changing this format would truncate addresses.

## Test and Build Signals
Build signals are clean compilation of all miXart files with consistent structure declarations and prototypes. Runtime signals tied to this header include correct card count, buffer notification decoding, stream pointer movement, and mixer cache values matching ALSA controls and firmware state.
