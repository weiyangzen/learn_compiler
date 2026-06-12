# Research: sources/linux/sound/pci/rme96.c

## Purpose

`rme96.c` is an ALSA PCI driver for the RME Digi96 family: Digi96, Digi96/8, Digi96/8 PRO, and Digi96/8 PAD/PST. It exposes S/PDIF PCM on all models, ADAT PCM on non-base models, model-dependent analog input/output controls, IEC958 controls, proc diagnostics, and suspend/resume state restoration.

Unlike `rme32.c`, this driver has distinct playback and capture hardware buffers and separate playback/capture start, position, reset, and interrupt-ack paths. It directly maps the hardware buffers into ALSA runtimes and uses I/O-memory copy/mmap callbacks.

## Important APIs and Data Structures

- Module parameters: `index`, `id`, and `enable`.
- `struct rme96` stores the spinlock, IRQ, physical/mapped I/O base, cached control register `wcreg`, cached IEC958 registers, cached additional register `areg`, analog volume cache, revision, suspend pointers/buffers, active substreams, frame-size logs, configured period sizes, ALSA card/PCM/control objects, and PCI device.
- Register constants divide the mapped region into playback buffer, record buffer, control register, additional register, separate IRQ confirms, position setters/resetters, and position readers.
- `RME96_WCR_*`, `RME96_RCR_*`, and `RME96_AR_*` bit definitions describe playback/capture enable, format, block size, ADAT mode, clocking, input source, monitor/attenuation bits, S/PDIF status bits, analog PAD/PST bits, DAC enable, and SPI-like DAC programming lines.
- PCM hardware descriptions are split into S/PDIF playback/capture and ADAT playback/capture.
- Control entries cover IEC958 defaults/stream/masks, input connector, loopback, sample clock source, monitor tracks, attenuation, and DAC playback volume. Analog-only controls are added only when the model has analog output.

## Control Flow

`snd_rme96_probe()` wraps `__snd_rme96_probe()` with `snd_card_free_on_error()`. The inner probe checks the static card slot and `enable` parameter, allocates a managed card, stores card and PCI pointers, calls `snd_rme96_create()`, allocates suspend buffers when sleep PM is enabled, names the card based on PCI device and revision, registers the card, and stores it in PCI driver data.

`snd_rme96_create()` enables PCI, requests regions, maps the MMIO range, requests a shared IRQ, reads revision, creates S/PDIF PCM, creates ADAT PCM for all but the base Digi96, assigns direct I/O-memory PCM ops, stops playback and capture, initializes default register state to 44.1 kHz internal/master normal playback with coaxial input, initializes analog capture state to 44.1 kHz, resets ADC and DAC, enables DAC, resets playback and capture buffer pointers, initializes analog volume to zero, creates controls, and installs proc diagnostics.

Input, clock, rate, format, and analog helpers update cached register state and immediately write it to hardware. `snd_rme96_capture_getrate()` handles analog input rate from `areg`, ADAT lock from receiver bits, and S/PDIF receiver rate decoding. `snd_rme96_playback_getrate()` follows slave clocking unless master mode or analog input forces internal behavior.

`hw_params` maps the ALSA runtime directly to the playback or capture hardware buffer. Playback validates slave-clock rates or programs the internal rate, updates playback format, checks period-byte compatibility with any configured capture stream, selects 2048- or 8192-byte interrupt block size, and applies active S/PDIF stream flags when in S/PDIF mode. If double-speed changes reset the DAC, it reapplies cached analog volume after a short delay. Capture configures capture format, sets analog capture rate when analog input is selected, otherwise validates receiver rate and ADAT/S/PDIF channel mode, enforces period-byte compatibility, and updates the hardware interrupt block size.

Open callbacks select S/PDIF versus ADAT playback mode, reject already-open directions, constrain buffer size to `RME96_BUFFER_SIZE`, constrain period bytes to either the already configured peer period or the 2048/8192-byte list, and limit rates when a valid slave-clock rate is detected. S/PDIF playback activates the IEC958 stream control.

Playback and capture have separate trigger callbacks. Each marks grouped substreams done, detects whether playback and capture are synchronized in the same ALSA group, and calls `snd_rme96_trigger()` with start/stop/resume operations for one or both directions. `snd_rme96_trigger()` resets positions, clears pending IRQs, updates start bits, and writes the cached control register.

`snd_rme96_interrupt()` reads the control register, exits with `IRQ_NONE` when neither playback nor capture IRQ is set, signals period elapsed for the relevant active substream, and acknowledges playback and capture IRQs separately.

Suspend saves playback/capture byte positions, copies both hardware buffers into vmalloc buffers, and disables the DAC. Resume restores positions by writing to set-position offsets, restores both buffers, resets ADC/DAC, re-enables DAC, reapplies analog volume on analog-output models, and returns the ALSA card to D0.

## Dependencies

- Linux PCI, MMIO, IRQ, delay, vmalloc, and PM APIs.
- ALSA core: managed card allocation, PCM creation, I/O-memory mmap and copy helpers, grouped trigger handling, constraints, controls, IEC958 status helpers, proc info, and power-state APIs.
- Model detection depends on PCI device IDs and revision byte checks, especially for Digi96/8 PAD versus PST and DAC type selection.
- Direct hardware-buffer access uses `readl()`, `writel()`, `memcpy_toio()`, `memcpy_fromio()`, `copy_from_iter_toio()`, `copy_to_iter_fromio()`, and `memset_io()`.

## Integration Points

- Registers as a PCI driver through `module_pci_driver(rme96_driver)` with PM ops attached to the PCI driver's embedded device driver.
- Creates `"Digi96 IEC958"` PCM device 0 with playback and capture streams on every supported card.
- Creates `"Digi96 ADAT"` PCM device 1 on Digi96/8, Digi96/8 PRO, and Digi96/8 PAD/PST, but not on base Digi96.
- Exposes IEC958 controls and makes the per-stream IEC958 control active only while S/PDIF playback is open.
- Exposes model-dependent input choices: base cards have optical/coaxial/internal, PRO adds XLR, PAD/PST handling maps revision-specific XLR/analog availability.
- Exposes analog output controls for models with analog output: monitor tracks, attenuation, and DAC playback volume.
- `/proc/asound/.../rme96` reports period size, input/rate/channel type, capture and playback format, output routing, clock source, S/PDIF flags, and analog settings when present.

## Risks

- Revision-dependent behavior is central. PAD/PST input choices and AD1852 versus AD1855 DAC programming depend on PCI device and revision, so misclassification changes visible controls and SPI volume encoding.
- The analog capture rate path appears to test `rme96->areg & RME96_AR_BITPOS_F2` rather than the `RME96_AR_FREQPAD_2` bit mask when deciding double-speed capture rate; this is a potential rate-decoding risk.
- Period size is global at the hardware interrupt-block level. Playback and capture must agree on period bytes, and the most recently configured stream writes `RME96_WCR_ISEL`.
- IRQ handling assumes the corresponding substream pointer is valid when an IRQ bit is set. Close paths stop active streams, but stale hardware IRQs would be risky.
- Suspend/resume copies full hardware buffers and restores positions through offset-address writes; this depends on allocated vmalloc suspend buffers and correct position masking.
- DAC reset on double-speed changes requires delayed volume reapplication. Missing or failed reapplication can alter analog output level.
- S/PDIF stream state changes mutate `wcreg` under lock and are tied to playback mode; controls must stay consistent when switching between ADAT and S/PDIF.

## Test and Build Signals

- Build requires ALSA PCI sound support, PM sleep support for suspend-buffer paths, and the relevant PCI ID definitions.
- Probe validation should check MMIO mapping, shared IRQ request, S/PDIF PCM creation, optional ADAT PCM creation, DAC/ADC initialization, controls, proc node, suspend-buffer allocation under PM, and card registration.
- PCM tests should cover S/PDIF playback/capture, ADAT playback/capture on supported models, grouped playback/capture start-stop synchronization, pause/resume, 2048- and 8192-byte periods, direct mmap/copy paths, and separate interrupt acknowledgments.
- Clock/rate tests should cover master, AutoSync, word clock, analog input capture, double-speed rates, and invalid receiver signal rejection.
- Control tests should cover model-specific input enumeration, IEC958 professional/consumer/non-audio/emphasis bits, loopback routing, analog monitor tracks, attenuation, and DAC playback volume limits.
- PM tests should verify suspend/resume restores hardware-buffer content, hardware positions, DAC enable state, and analog volume.
