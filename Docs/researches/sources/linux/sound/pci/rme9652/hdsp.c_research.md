# Research: sources/linux/sound/pci/rme9652/hdsp.c

## Purpose

`hdsp.c` is the ALSA PCI driver for RME Hammerfall DSP audio interfaces. It binds the Xilinx Hammerfall DSP PCI device, maps the card register window, allocates and programs DMA buffers, loads firmware for external I/O-box based cards, and exposes ALSA PCM, raw MIDI, control, hwdep ioctl, and `/proc` diagnostic interfaces.

The driver supports several related hardware layouts through one state object: Digiface, Multiface, RPM, HDSP 9652, and HDSP 9632. Much of the file translates ALSA-facing abstractions such as rates, channel counts, mixer controls, MIDI substreams, and hwdep ioctls into direct MMIO register writes and reads.

## Important APIs and Data Structures

The central data structure is `struct hdsp`. It owns the card lock, PCM substream pointers, two `struct hdsp_midi` ports, cached control registers, firmware state, I/O type, channel limits, DMA buffer metadata, current sample rate, channel map, PCI/MMIO resources, ALSA object pointers, the software mixer matrix, and the last DDS frequency value. Most functions take `struct hdsp *` and either update cached state plus hardware registers or report state through ALSA interfaces.

`struct hdsp_midi` wraps one raw MIDI endpoint with an input substream, output substream, timer-driven output polling state, pending input flag, and its own spinlock. `struct hdsp_9632_meters` mirrors the HDSP 9632 meter register layout so meter copy paths can read peak/RMS values with typed offsets.

The hardware contract is encoded as register offsets and bit masks: `HDSP_controlRegister`, `HDSP_statusRegister`, `HDSP_control2Reg`, MIDI data/status registers, DMA buffer address registers, FIFO registers, meter bases, clock bits, SPDIF bits, sync bits, latency bits, RPM-specific bits, and H9632 gain/loopback bits. `hdsp_read()` and `hdsp_write()` are the low-level MMIO accessors used throughout.

ALSA integration is through static ops tables and descriptors:

- `snd_hdsp_playback_ops` and `snd_hdsp_capture_ops` implement PCM open, close, ioctl, hw_params, prepare, trigger, pointer, copy, and silence handling.
- `snd_hdsp_midi_input` and `snd_hdsp_midi_output` implement raw MIDI open, close, and trigger operations.
- `snd_hdsp_controls`, `snd_hdsp_9632_controls`, `snd_hdsp_rpm_controls`, and generated `snd_kcontrol_new` entries expose mixer, clock, sync, SPDIF, DDS, RPM, AEB, gain, and loopback controls.
- `snd_hdsp_hwdep_ioctl()` implements the hwdep ABI for meter reads, configuration reads, version queries, firmware uploads, mixer reads, and HDSP 9632 AEB status.

Static channel maps such as `channel_map_df_ss`, `channel_map_mf_ss`, `channel_map_ds`, `channel_map_H9632_ss`, `channel_map_H9632_ds`, and `channel_map_H9632_qs` translate ALSA logical channel indexes to hardware DMA channel buffers for single-speed, double-speed, and quad-speed modes.

## Control Flow

Driver entry starts at `module_pci_driver(hdsp_driver)`, whose probe callback is `snd_hdsp_probe()`. Probe allocates an ALSA card with private `struct hdsp`, stores PCI/card pointers, and calls `snd_hdsp_create()`. Creation initializes locks and cached state, reads the PCI revision to classify the card, enables the PCI device, requests regions, maps MMIO, registers the shared IRQ, allocates aligned capture/playback DMA buffers, and writes their bus addresses to the card.

Initialization then diverges by hardware. HDSP 9652 and 9632 cards do not use the external I/O-box firmware path and proceed to I/O enablement, hwdep creation, channel discovery, MIDI FIFO flush, default setup, ALSA device creation, and card registration. Digiface, Multiface, and RPM wait for an I/O box, detect the box type, and either request firmware through the kernel firmware loader or defer full ALSA device creation until firmware is later uploaded through hwdep. Firmware loading uses the FIFO programming sequence in `snd_hdsp_load_firmware_from_cache()` and then restores defaults if the card was already initialized.

PCM runtime starts in `snd_hdsp_playback_open()` or `snd_hdsp_capture_open()`. Open verifies I/O box and firmware state, assigns runtime hardware descriptors, binds the correct DMA buffer, records the caller PID, installs constraints for period sizes, sample rates, and channel counts, and adds custom rate/channel refinement rules. `snd_hdsp_hw_params()` enforces duplex compatibility between capture and playback users, sets the sample rate with `hdsp_set_rate()` when the clock is not locked, and programs the interrupt interval. `snd_hdsp_prepare()` resets the hardware pointer when stopped. `snd_hdsp_trigger()` starts or stops the hardware engine, keeps grouped capture/playback streams synchronized, silences playback when needed, and toggles `HDSP_Start` plus audio interrupt enable bits.

Interrupt handling is centralized in `snd_hdsp_interrupt()`. It reads pending audio and MIDI bits, acknowledges the interrupt, reports PCM period elapsed callbacks for active capture/playback substreams, and handles MIDI input either directly or by disabling the MIDI interrupt and queuing `hdsp_midi_work()` on `system_highpri_wq`. Raw MIDI output is timer-polled by `snd_hdsp_midi_output_timer()` because output is not interrupt driven.

Control changes generally follow a read/modify/write pattern on cached `control_register` or `control2_register`. Clock source, sample rate, preferred sync reference, SPDIF settings, gain controls, RPM controls, precise pointer mode, MIDI work mode, DDS offset, mixer matrix entries, and H9632 loopback controls all update cached software state and then write the relevant hardware register or mixer address. `snd_hdsp_create_controls()` chooses which controls are present based on `io_type`.

Hwdep ioctls check hardware readiness before touching device state. Meter reads dispatch to card-specific layouts: `hdsp_get_peak()` for external-box cards, `hdsp_9652_get_peak()` for HDSP 9652, and `hdsp_9632_get_peak()` for HDSP 9632. Firmware upload copies user firmware into `fw_uploaded`, marks it cached, loads it, and if initialization was deferred, enables I/O and creates the remaining ALSA devices.

## Dependencies

The file depends heavily on Linux PCI, firmware, interrupt, workqueue, timer, VM allocation, MMIO, endian, and user-copy APIs. It uses managed PCI/device helpers such as `pcim_enable_device()`, `pcim_request_all_regions()`, `devm_ioremap()`, `devm_request_irq()`, and `snd_devm_alloc_pages()`.

ALSA dependencies include core card allocation/registration, PCM runtime and constraints, raw MIDI, controls, proc info, hwdep devices, DMA buffers, IEC958 AES helpers, and public HDSP ioctl structures from `<sound/hdsp.h>`. The file also relies on kernel guard/scoped guard spinlock helpers, `copy_to_user()`/`copy_from_user()`, `copy_to_iter()`/`copy_from_iter()`, `array_index_nospec()`, `request_firmware()`, `release_firmware()`, `vmalloc()`, and `vfree()`.

Firmware filenames are declared with `MODULE_FIRMWARE()` and selected at runtime: `rpm_firmware.bin`, `multiface_firmware.bin`, `multiface_firmware_rev11.bin`, `digiface_firmware.bin`, and `digiface_firmware_rev11.bin`.

## Integration Points

The PCI integration point is the `snd_hdsp_ids` table for the Xilinx Hammerfall DSP device and `hdsp_driver.probe`. ALSA card integration is completed by `snd_card_register()` either during initial probe or after deferred firmware upload.

The PCM integration point is one playback and one capture device created by `snd_hdsp_create_pcm()`. Noninterleaved 32-bit samples are copied into per-channel DMA areas selected by the active channel map. The driver reports hardware pointers from status register bits, with an optional precise pointer mode.

The raw MIDI integration point is `snd_hdsp_create_midi()`. All cards expose MIDI port 0; Digiface and HDSP 9652 expose a second port. MIDI input is interrupt driven, while MIDI output is pushed by a short-period timer.

The control integration point is `snd_hdsp_create_controls()`, which builds the user-visible mixer/control surface from common controls plus card-specific RPM, H9632, H9652, AEB, ADAT sync, and loopback controls. Control callbacks use ALSA kcontrol private data to recover `struct hdsp`.

The hwdep integration point is `snd_hdsp_create_hwdep()` and `snd_hdsp_hwdep_ioctl()`. This interface is used for legacy/user-space firmware upload, version discovery, configuration snapshots, mixer matrix export, and meter reads.

The `/proc` integration point is `snd_hdsp_proc_init()`, which creates a read-only `hdsp` info entry. Its read callback reports buffers, IRQ/MMIO addresses, cached and live register state, firmware/I/O-box state, MIDI status, clock/sync state, SPDIF state, RPM state, H9632 gain/AEB state, and lock/sync diagnostics.

## Risks

Hardware state is split between cached fields and MMIO registers. Any path that mutates `control_register`, `control2_register`, channel maps, mixer matrix, or rate state without the expected locking can race with interrupts, PCM operations, or controls. Several comments explicitly assume the caller already holds `hdsp->lock` or is in initialization.

Firmware and I/O-box readiness gates are critical. Some paths can auto-load firmware, while trigger deliberately does not. Deferred initialization means user-visible ALSA devices may be created after hwdep firmware upload, so error handling must avoid double creation while still registering the card when initialization completes.

Sample-rate changes alter channel maps and available channels. `hdsp_set_rate()` rejects speed-mode transitions while streams are open, but externally driven AutoSync changes are noted as difficult to solve. Bugs here can expose invalid channels, wrong DMA offsets, or inconsistent duplex parameters.

The DMA layout uses large per-channel buffers and aligns bus addresses to 64 KiB boundaries after allocation. Incorrect size, alignment, or channel-map assumptions would lead to hardware reading or writing the wrong memory. `snd_hdsp_channel_info()` uses `array_index_nospec()` for channel indexes, showing that channel indexes are treated as user-influenced.

Mixer writes differ sharply by hardware. HDSP 9652/9632 mixer memory must be written as paired 16-bit values inside 32-bit writes, while external-box cards use FIFO writes. Address bounds and card-specific cutoffs prevent unsupported mixer addresses; mistakes could corrupt hardware mixer state or hang waiting for FIFO space.

Meter copy paths read live MMIO and copy directly to user structures. The 9652, 9632, and external-box layouts differ in ordering, word width, and speed-mode channel skipping, so these paths are sensitive to off-by-one errors and endian assumptions.

MIDI uses both IRQ and timer/workqueue paths. The code disables MIDI input interrupts while workqueue processing is pending, then re-enables them from the read path. Incorrect pending or timer state handling can drop MIDI bytes, spin timers, or leave interrupts disabled.

## Test and Build Signals

The basic build signal is successful compilation as the ALSA PCI driver module using kernel configuration that includes PCI, ALSA PCM/control/rawmidi/hwdep support, and firmware loading. This file uses modern kernel APIs such as guard/scoped spinlock helpers, `copy_to_iter()`/`copy_from_iter()`, and managed device allocation, so compile failures would often indicate kernel API drift.

Probe-time validation should cover PCI device enablement, region request, MMIO mapping of `HDSP_IO_EXTENT`, IRQ registration, DMA allocation, DMA address programming, card revision classification, and card registration. For external-box cards, useful signals include successful I/O-box detection, firmware request by the expected filename, firmware size check against `HDSP_FIRMWARE_SIZE`, FIFO programming completion, and deferred initialization through hwdep upload when firmware is unavailable during probe.

Runtime PCM tests should exercise playback and capture open/close, duplex open by same and different PIDs, supported period sizes, rate/channel constraint refinement, speed-mode transitions, trigger start/stop synchronization, silence fill paths, hardware pointer reporting with precise pointer disabled and enabled, and H9632 quad-speed rates.

Control and hwdep tests should verify SPDIF settings, clock source and sync reference changes, DDS offset handling, H9632 gain/AEB/loopback controls, RPM input/bypass/disconnect controls, mixer matrix write/read behavior, configuration ioctl snapshots, meter ioctl layout per card type, and firmware upload rejection once firmware is cached or loaded.

MIDI tests should cover both available ports on Digiface/HDSP 9652 and single-port cards, input interrupt delivery with and without `use_midi_work`, output timer transmission, FIFO flush on open, and interrupt re-enable after queued MIDI work.
