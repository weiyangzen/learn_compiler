# Research: sources/linux/sound/pci/rme9652/hdspm.c

## Purpose

`hdspm.c` is an ALSA PCI driver for RME Hammerfall DSP/HDSPe-family interfaces backed by a Xilinx PCI device ID. It supports several board personalities selected from firmware revision, including MADI, MADIface, AES32, RayDAT, and AIO. The file owns PCI probing, MMIO register programming, PCM playback/capture, raw MIDI ports, hardware mixer controls, optional TCO time-code support, hwdep ioctls, and `/proc` diagnostics.

The driver exposes one joint-duplex PCM device with non-interleaved 32-bit samples, one to four raw MIDI endpoints depending on card/TCO presence, a large ALSA control surface for clocking/routing/mixer/TCO state, and a hwdep interface for userspace tools that need peak/RMS meters, mixer snapshots, version/config/status data, or LTC data.

## Important APIs and Data Structures

- Module parameters: `index`, `id`, and `enable` select ALSA card instances.
- Register constants define the MMIO ABI: `HDSPM_controlRegister`, `HDSPM_statusRegister`, `HDSPM_statusRegister2`, DMA page address windows, channel enable bases, mixer base, MIDI registers, DDS frequency register, TCO registers, and many control/status bit masks.
- `struct hdspm` is the central device state. It caches control/settings registers, tracks card type, firmware revision, IRQ, PCI/card/PCM/hwdep pointers, stream ownership PIDs, running stream mask, DMA buffers, channel counts, active channel maps, port-name tables, MIDI ports, mixer cache, optional `struct hdspm_tco`, autosync text tables, serial number, and peak/RMS buffer.
- `struct hdspm_midi` stores one raw MIDI endpoint's register offsets, ALSA substreams, timer, lock, pending flag, interrupt-enable bit, and IRQ bit.
- `struct hdspm_tco` caches optional time-code option settings such as input, frame rate, pull, wordclock conversion, sample-rate mode, and termination.
- Static channel maps and port-name arrays translate ALSA channel indexes to hardware DMA channel numbers and user-visible port names for each card and speed mode.
- ALSA operation tables include `snd_hdspm_ops` for PCM and `snd_hdspm_midi_input`/`snd_hdspm_midi_output` for raw MIDI.
- Control arrays such as `snd_hdspm_controls_madi`, `snd_hdspm_controls_aio`, `snd_hdspm_controls_raydat`, `snd_hdspm_controls_aes32`, and `snd_hdspm_controls_tco` select card-specific mixer and clock controls.
- The hwdep ioctl entry point `snd_hdspm_hwdep_ioctl()` handles `SNDRV_HDSPM_IOCTL_*` structures declared through `<sound/hdspm.h>`.

## Control Flow

PCI binding starts at `module_pci_driver(hdspm_driver)`, whose probe path allocates a devm-managed ALSA card, stores `struct hdspm` in `card->private_data`, and calls `snd_hdspm_create()`. Creation reads `PCI_CLASS_REVISION` to identify the board personality, enables the PCI device, sets bus mastering, maps BAR 0 with `pcim_iomap_region()`, installs the shared IRQ, allocates the mixer cache, configures channel counts/maps/port tables, detects optional TCO hardware, derives autosync labels, reads a serial number for non-MADIface cards, and then creates ALSA devices.

`snd_hdspm_create_alsa_devices()` creates the PCM, MIDI devices, control elements, hwdep device, and proc files, then initializes default clock/mixer/runtime state. It calls `snd_hdspm_set_defaults()` and `hdspm_update_simple_mixer_controls()`. A later `snd_card_register()` occurs both inside this helper and again in `snd_hdspm_probe()`, which is a noteworthy integration risk because normal ALSA driver structure registers once.

PCM open uses `snd_hdspm_open()` for both playback and capture. It records the current process as owner, sets sync-start behavior, assigns hardware capabilities, constrains period size/buffer size by card type, and adds channel/rate rules that force valid single/double/quad-speed channel counts. `snd_hdspm_hw_params()` enforces compatible rate and period size when capture and playback are open by different processes, calls `hdspm_set_rate()`, programs the interrupt interval, allocates a scatter-gather runtime buffer, writes per-channel page addresses to the hardware, and enables channel DMA. For non-AES32 cards it also toggles the native float-format control bit when requested.

`snd_hdspm_trigger()` maintains a bitmask of running streams. It coordinates synchronized capture/playback groups, silences playback when capture runs without playback, and starts/stops the hardware engine through `hdspm_start_audio()` and `hdspm_stop_audio()` when the aggregate running state changes. `snd_hdspm_hw_pointer()` reads hardware position through `hdspm_hw_pointer()`, using a real byte-position mask for RayDAT/AIO and a double-buffer ID for other cards.

The interrupt handler `snd_hdspm_interrupt()` reads status, acknowledges audio/MIDI interrupts, calls `snd_pcm_period_elapsed()` for active PCM streams, and defers MIDI input handling to `hdspm_midi_work()` after disabling the relevant MIDI interrupt bit. MIDI output is timer-driven because comments state output is not interrupt driven.

Mixer/control callbacks mostly read or update cached register bits under the device spinlock, restart audio around disruptive routing changes where needed, and notify ALSA controls when access changes. `hdspm_set_rate()` validates AutoSync/master behavior, prevents speed-mode changes while streams are open, writes frequency bits and DDS values, updates active channel maps/port names/max channel counts, and can return a warning-style failure when AutoSync prevents programming.

## Dependencies

- Linux PCI, interrupt, MMIO, allocation, nospec, delay, and math helpers.
- ALSA core, control, PCM, PCM params, info/proc, rawmidi, hwdep, initval, and AES definitions.
- `<sound/hdspm.h>` for userspace ABI structs, ioctl numbers, card type enums, mixer structures, peak/RMS structures, TCO/LTC structs, and constants.
- Hardware-specific Xilinx/RME register layout, firmware revision values, and board-specific channel wiring encoded directly in this file.
- ALSA managed card and PCI resource helpers such as `snd_devm_card_new()`, `pcim_enable_device()`, `pcim_iomap_region()`, `devm_request_irq()`, `snd_pcm_lib_preallocate_pages_for_all()`, and `snd_pcm_lib_malloc_pages()`.

## Integration Points

- Kernel PCI core matches `snd_hdspm_ids` and invokes `snd_hdspm_probe()`.
- ALSA card registration exposes PCM, controls, rawmidi, hwdep, and proc entries.
- Userspace mixers and control tools interact through card-specific `snd_kcontrol_new` arrays.
- Userspace HDSPM tools can use hwdep ioctls to fetch meter data, mixer state, config/status/version data, and LTC/TCO details.
- PCM mmap/non-interleaved users depend on the channel maps, `SNDRV_PCM_IOCTL1_CHANNEL_INFO`, and the per-channel DMA page programming in `hdspm_set_channel_dma_addr()`.
- `/proc/asound/...` diagnostics are provided by card-type-specific proc readers and debug/port readers.
- Optional TCO hardware changes MIDI port count, control list, autosync labels, hwdep version flags, and TCO register writes.

## Risks

- `snd_hdspm_create_alsa_devices()` calls `snd_card_register(card)`, and `snd_hdspm_probe()` calls `snd_card_register(card)` again after naming the card. This double-registration pattern is suspicious and should be checked against ALSA expectations.
- Many card personalities share bit positions with different meanings. AES32, MADI, RayDAT, and AIO branches must preserve the correct register namespace or controls can program the wrong hardware behavior.
- Rate changes alter speed mode, channel maps, and visible channel counts. The driver blocks such changes while streams are open, but externally driven AutoSync changes are described as hard to solve and can still invalidate assumptions.
- DMA programming is per-channel scatter-gather page-address based. Bad channel maps, negative map entries, or wrong `params_channels()` rules would point hardware at missing pages or enable wrong channels.
- The mixer hardware is write-only, so ALSA reads depend on the software `hdspm->mixer` cache staying coherent with every register write path.
- MIDI interrupt handling disables input interrupts until workqueue processing completes. Missed reenables or pending-state races can stall MIDI input.
- Several paths use card-type special cases for 32-sample periods, DDS constants, and buffer pointer interpretation; regressions may affect only one board type.
- Hwdep ioctl copies raw kernel-cached or register-derived structures to userspace. Structure layout compatibility and compat ioctl handling depend on `<sound/hdspm.h>`.

## Test/Build Signals

- Build signal: this file should compile as part of the ALSA PCI RME9652 driver set with kernel headers that provide `guard()`/`scoped_guard()` lock helpers, `kzalloc_obj()`, and the current ALSA hwdep/PCM APIs.
- Probe-level smoke signal: supported PCI hardware should log the detected card name, firmware revision-dependent personality, mapped BAR, IRQ, optional AEB/TCO modules, and serial-derived card ID where available.
- PCM tests should cover open/hw_params/trigger/pointer/release for playback-only, capture-only, and synchronized duplex, across single, double, and quad rates and the RayDAT/AIO 32-sample period special case.
- Control tests should exercise clock source, preferred sync, input selection, speed mode, simple mixer access changes, TCO controls when present, and card-specific control availability.
- MIDI tests should verify input IRQ deferral/workqueue behavior, timer-driven output, and increased MIDI port count when TCO is detected.
- Hwdep tests should verify `GET_PEAK_RMS`, `GET_CONFIG`, `GET_STATUS`, `GET_VERSION`, `GET_MIXER`, and `GET_LTC` copy expected data and reject unknown commands with `-EINVAL`.
