# Research: sources/linux/sound/pci/asihpi/asihpi.c

## Purpose

This file implements the ALSA PCI front end for AudioScience ASI HPI adapters. It bridges ALSA PCM, mixer, proc, and hwdep interfaces to the low-level HPI API, supports DMA or copied-buffer stream operation, optional interrupt-driven low-latency mode, grouped stream starts, dynamic format/rate discovery, rich mixer control translation, and PCI probe/remove lifecycle management.

## Important APIs/data structures

- Module parameters configure ALSA index/id/enable, HPI hwdep exposure, build information, and default adapter sample rate.
- `struct snd_card_asihpi` is the per-card ALSA state. It references the ALSA card, PCI device, HPI adapter, mixer handle, clock cache, DMA/grouping/MRX capabilities, update interval, channel bounds, and stream start/stop strategy.
- `struct snd_card_asihpi_pcm` is per-stream state. It stores the HPI stream handle, ALSA substream, HPI format, timer, host/DMA offsets, period and buffer sizes, bytes/sec, drained count, and host-buffer attachment state.
- `struct hpi_control` normalizes HPI mixer control metadata before creating ALSA controls.
- Helper wrappers such as `hpi_stream_start()`, `hpi_stream_stop()`, `hpi_stream_get_info_ex()`, and grouping helpers hide whether a stream handle is input or output.
- ALSA PCM ops are `snd_card_asihpi_playback_mmap_ops` and `snd_card_asihpi_capture_mmap_ops`; hwdep ops are `snd_asihpi_hpi_open()`, `snd_asihpi_hpi_ioctl()`, and `snd_asihpi_hpi_release()`.

## Control flow

Module init calls `asihpi_init()` and registers the PCI driver. Probe first initializes the low-level HPI adapter with `asihpi_adapter_probe()`, obtains the adapter index from PCI driver data, then tries to allocate an ALSA card using the hardware adapter index before falling back to configured ALSA indices. It records HPI capabilities, update interval, interrupt mode, DMA capability, and channel limits. It creates PCM devices, enumerates HPI mixer controls into ALSA controls, optionally sets the sample clock local rate, creates a proc info node and HPI hwdep node, names the card, and registers it.

PCM open allocates per-stream state, opens the matching HPI outstream or instream, sets up a timer, derives runtime hardware constraints from adapter capabilities, queries supported formats/rates through HPI, enables sync-start when grouping is available, and applies period-size constraints based on update interval. `hw_params` converts ALSA format to HPI format, creates an `hpi_format`, resets and configures instreams, optionally grants the adapter a bus-master host buffer, and records bytes/sec, buffer size, and period size. Prepare resets stream offsets and HPI stream state.

Trigger start optionally preloads one playback period, groups compatible linked streams, starts the selected timer or interrupt pacing mechanism, and starts the HPI stream when needed. Trigger stop disables pacing, forces grouped streams back to setup, stops and resets HPI streams, and resets groups. Pause maps to HPI stream stop/start without full reset. The timer/ISR function polls HPI stream state and buffer counts, computes modulo buffer positions across linked streams, copies periods between ALSA DMA memory and HPI streams when bus mastering is unavailable, updates host and elapsed offsets, signals `snd_pcm_period_elapsed()`, and reschedules itself unless interrupt mode is driving callbacks.

Mixer creation opens the HPI mixer and enumerates up to 2000 controls by index. It translates volume, level, mux, channel mode, meter, sample clock, tuner, AES/EBU transmitter, and AES/EBU receiver controls into ALSA mixer elements with generated names based on source/destination nodes. Unsupported or connection-only controls are ignored or logged when mixer dumping is enabled.

Remove disables HPI interrupt callbacks/rate, frees the ALSA card, clears the HPI card pointer, and removes the low-level adapter. Module exit unregisters the PCI driver and shuts down HPI support.

## Dependencies

This file depends on the public HPI API from `hpi.h`, low-level ASIHPI adapter and ioctl helpers from sibling objects in the same module, ALSA core PCM/control/hwdep/proc APIs, Linux PCI APIs, timer APIs, and module init/exit registration. It assumes HPI handles encode stream object type so `hpi_handle_object()` can dispatch generic stream helpers.

## Integration points

- PCI matching targets AudioScience adapters behind TI DSP6205 or PCI2040 device IDs with AudioScience subsystem vendor IDs.
- ALSA publishes card driver `ASIHPI`, PCM `Asihpi PCM`, mixer `Asihpi Mixer`, proc file `info`, and hwdep device `asihpi (HPI)`.
- HPI hwdep delegates user ioctls to `asihpi_hpi_ioctl()` when `enable_hpi_hwdep` is true.
- Interrupt-mode adapters set `hpi->interrupt_callback = snd_card_asihpi_isr`; timer-mode adapters use per-stream timers.
- PCM capabilities and mixer controls are not hard-coded; they are queried from HPI adapter properties, streams, and mixer enumeration.

## Risks

- Timer and interrupt paths share the same stream-progress routine; offset, modulo, and grouping mistakes can produce XRUNs, duplicate period notifications, or incorrect pointers.
- `snd_card_asihpi_trigger()` uses linked-stream traversal but deliberately does not link capture and playback; future changes must preserve that split.
- DMA-capable and non-DMA paths differ: DMA grants the adapter the ALSA buffer, while non-DMA copies period chunks manually and must handle wraparound correctly.
- Mixer names are generated into fixed-size ALSA control-name buffers and can truncate for complex routes.
- Probe uses adapter index as a preferred ALSA card number before falling back; systems with many adapters or non-default `id[]` values can hit index assumptions.
- HPI errors are often logged through `hpi_handle_error()` but not always propagated to ALSA callers, so some hardware failures may surface as degraded behavior rather than immediate open/probe failure.

## Test/build signals

- Build should succeed as part of the composite `snd-asihpi` module with all HPI implementation objects linked.
- Probe signals include successful low-level adapter probe, ALSA card allocation, capability reads, PCM creation, mixer enumeration count, hwdep creation, and `snd_card_register()`.
- PCM runtime tests should cover playback and capture open/close, mmap buffer setup, DMA and non-DMA adapters, grouped starts, pause/resume, timer mode, interrupt mode, and XRUN behavior when playback drains.
- Mixer tests should verify volume/switch, level, mux, meter, channel mode, sample clock, tuner, and AES/EBU controls on hardware that exposes them.
- Removal tests should confirm interrupt callbacks are disabled before freeing the ALSA card and low-level adapter state.
