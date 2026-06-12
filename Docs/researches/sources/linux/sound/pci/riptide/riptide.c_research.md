# Research: sources/linux/sound/pci/riptide/riptide.c

## Purpose

`riptide.c` is an ALSA PCI driver for Conexant/Rockwell Riptide audio hardware. It binds the PCI audio function, loads `riptide.hex` firmware when the on-card firmware version is not the expected one, exposes PCM playback/capture, AC97 mixer access, optional MPU-401 MIDI, optional OPL3 FM synthesis, proc diagnostics, power-management callbacks, and a separate optional gameport PCI driver.

The driver is built around a firmware command interface rather than direct PCM register programming. Most hardware operations are encoded as mailbox commands sent through two command ports in the MMIO/PIO register block.

## Important APIs and Data Structures

- Module parameters: `index`, `id`, `enable`, `joystick_port`, `mpu_port`, and `opl3_port` select card registration and legacy I/O features.
- `struct snd_riptide` is the card-private state. It owns the ALSA card, PCI device, firmware handle, command interface, PCM/MIDI/OPL3/AC97 objects, active substreams, legacy port addresses, IRQ accounting, and suspend state.
- `struct cmdif` wraps the low-level command mailbox: device pointer, `struct riptideport *hwport`, spinlock, command timing counters, error count, and reset state.
- `struct riptideport` and `struct cmdport` describe the hardware register layout for audio control/status and the two command ports.
- `struct pcmhw` is per-substream runtime state. It tracks selected LBUS paths, source/sink IDs, stream ID, mixer, sample-rate converter IDs, format/rate/channels, SG descriptor DMA buffer, buffer size, page count, current state, and software pointer accounting.
- `struct sgd` is the hardware scatter-gather descriptor with next-link, segment physical address, segment length, and status/control bits.
- The `SEND_*` macros wrap `sendcmd()` for firmware commands such as firmware memory access, stream start/stop, stream position, path selection, source-rate setup, digital mixer access, and AC97 register access.
- ALSA callbacks are installed through `snd_riptide_playback_ops` and `snd_riptide_capture_ops`; both use the same `hw_params`, `hw_free`, `prepare`, `trigger`, and `pointer` logic.

## Control Flow

Probe enters through `snd_card_riptide_probe()`, which wraps `__snd_card_riptide_probe()` with `snd_card_free_on_error()`. The inner probe allocates a managed ALSA card, calls `snd_riptide_create()`, creates the PCM device, creates the AC97 mixer, configures legacy MPU/OPL3/gameport PCI config registers, optionally registers MIDI and OPL3 devices, initializes proc output, registers the card, and stores the card in PCI driver data.

`snd_riptide_create()` enables the PCI device, requests regions, disables audio interrupts, installs a shared threaded IRQ, sets bus mastering, and calls `snd_riptide_initialize()`. Initialization creates `struct cmdif` if necessary and calls `riptide_reset()`.

`riptide_reset()` clears command statistics, calls `try_to_load_firmware()` up to `RESET_TRIES`, resets AC97, clears firmware path lists/DMA, writes several ARM-side control bits, configures modem/FM/I2S paths, sets mixer gains, allocates default LBUS paths, and enables audio interrupts. `try_to_load_firmware()` performs global reset, waits for the firmware-ready status, reads the firmware version with `SEND_GETV`, and, if needed, requests and parses `riptide.hex`. The firmware loader parses Intel HEX records through `atoh()`, `senddata()`, and `loadfirmware()` and writes firmware bytes via memory-access commands.

PCM open saves the substream pointer and allocates a zeroed `struct pcmhw`. Playback supports three substreams, with each substream mapped to a different stream/source/path set. Capture uses one substream. `hw_params` allocates a DMA buffer for up to `DESC_MAX_MASK + 1` SG descriptors while the PCM sample buffer itself is managed as device SG memory by `snd_pcm_set_managed_buffer_all()`.

`snd_riptide_prepare()` chooses an LBUS path according to channel count, sample format, and whether the stream is native 48 kHz signed 16-bit stereo/mono. It builds a circular SG descriptor chain over the ALSA SG buffer, frees/reallocates firmware LBUS paths when the conversion path changes, then updates sample format and sample-rate converter settings through firmware commands.

`snd_riptide_trigger()` sends firmware stream commands. Start/resume sends `SEND_SSTR`, enables interrupts, unmutes the stream mixer, marks `ST_PLAY`, and resets pointer counters. Stop/suspend mutes the mixer, sends `SEND_KSTR`, marks `ST_STOP`, and polls `SEND_GPOS` for a stable stopped position. Pause sends `SEND_PSTR`; pause release restarts with `SEND_SSTR`.

The top-half IRQ handler `snd_riptide_interrupt()` acknowledges audio, MPU, and unexpected interrupt status. The threaded handler `riptide_handleirq()` walks all active playback and capture substreams, scans SG descriptor status bits, accumulates completed bytes, clears end-of-block/end-of-stream/end-of-chain bits, updates software pointer state, and calls `snd_pcm_period_elapsed()` when a period boundary has passed.

Suspend marks the card D3hot and suspends AC97. Resume reinitializes the chip and resumes AC97. Free performs a hardware reset and releases the firmware.

## Dependencies

- Linux PCI core: `pcim_enable_device()`, `pcim_request_all_regions()`, `pci_set_master()`, PCI IDs, and config-space legacy base writes.
- ALSA core: `snd_devm_card_new()`, `snd_card_register()`, PCM core, proc info, control core, AC97, MPU-401 UART, OPL3, and managed PCM DMA helpers.
- Firmware loader: `request_firmware()` and `release_firmware()` for `riptide.hex`.
- Kernel IRQ and synchronization APIs: shared threaded IRQs, `spinlock_t`, `udelay()`, and PM helper macros.
- Optional input gameport API when `SUPPORT_JOYSTICK` is enabled.
- I/O helpers: `inl()` and `outl()` through the local port access macros.

## Integration Points

- Registers as an ALSA PCI driver through `module_init()`/`module_exit()` and `pci_register_driver()`, not `module_pci_driver()`, because it also conditionally registers a second joystick PCI driver.
- Exposes one PCM named `RIPTIDE` with three playback substreams and one capture substream.
- Bridges ALSA AC97 mixer accesses through firmware commands `SEND_SACR` and `SEND_RACR`.
- Optional legacy MIDI uses `snd_mpu401_uart_new()` after programming the extended PCI MPU base and interrupt-enable mask.
- Optional FM synthesis uses `snd_opl3_create()` and `snd_opl3_hwdep_new()` after programming the extended PCI FM base.
- `/proc/asound/.../riptide` reports firmware version, IRQ counts, raw port values, mixer values, command statistics, active stream state, rates, and current firmware paths.
- Runtime PM integration is via `DEFINE_SIMPLE_DEV_PM_OPS`.

## Risks

- `sendcmd()` is a busy-waiting, lock-protected hardware mailbox path. Timeout, stale status bits, or firmware non-responsiveness can cascade into repeated command errors and reset attempts.
- Firmware loading assumes Intel HEX formatting and writes data in nibble-swapped 32-bit chunks. Bad firmware data or command failures can leave the device partially initialized.
- SG descriptor construction is delicate: descriptor length/status fields drive interrupt accounting, and a wrong size/page calculation could break period notifications or DMA looping.
- LBUS path allocation/freeing is recursive and depends on sentinel-terminated path arrays plus `SPLIT_PATH` encoding. Incorrect path tables can leak firmware paths or route audio through the wrong conversion/mixer chain.
- IRQ handling scans descriptors in the threaded handler and uses software pointer repair when hardware position appears behind `data->pointer`; underruns or unexpected `EOS_STATUS` are reported but not deeply recovered beyond stopping state.
- Legacy I/O programming for MPU/OPL3/gameport can conflict with platform resources if module parameters select occupied ports.
- Resume reinitializes firmware paths and AC97 but does not preserve every runtime stream detail; active streams rely on ALSA power handling around suspend.

## Test and Build Signals

- Build requires ALSA PCI sound support plus firmware availability declaration `MODULE_FIRMWARE("riptide.hex")`; runtime initialization requires the firmware file if the card firmware version does not match `firmware_versions`.
- Probe failure signals include inability to enable PCI, request regions, request IRQ, load firmware, initialize AC97, create PCM, or register optional legacy devices.
- Useful runtime validation is card registration, `/proc/asound/.../riptide` output showing sane firmware and command statistics, successful AC97 mixer reads/writes, and period interrupts advancing playback/capture pointers.
- PCM smoke tests should cover all three playback substreams, capture, non-48 kHz conversion paths, mono/stereo formats, pause/release, suspend/resume, and stream stop stability.
- Interrupt-sharing behavior should be checked because the top half returns `IRQ_HANDLED` after acknowledging supported status, and the threaded handler depends on active ALSA substream state.
