# Research: sources/linux/sound/pci/via82xx.c

## Purpose

`via82xx.c` is the ALSA PCI driver for VIA VT82xx southbridge AC'97 audio controllers, covering VT82C686-class and VT8233/8235/8237/8251-class devices. It probes PCI audio functions, initializes AC-link and AC'97 mixer state, creates ALSA PCM devices for playback/capture, supports VIA823x DXS and multichannel paths, exposes mixer/proc controls, and handles suspend/resume and optional VIA686 legacy MIDI/gameport integration.

## Important APIs and Data Structures

- Module parameters include `index`, `id`, `mpu_port`, optional `joystick`, `ac97_clock`, `ac97_quirk`, `dxs_support`, `dxs_init_volume`, and `nodelay`.
- `struct via82xx` is the per-card state: PCI/card pointers, I/O port, IRQ, chip/revision, AC'97 bus/codec, PCM devices, per-stream `struct viadev` entries, rate locks, DXS/SPDIF flags, legacy config snapshots, and optional gameport.
- `struct viadev` tracks one scatter-gather DMA channel: register offset/port, direction, current substream, descriptor table, period index table, buffer sizes, shadow-status shift, and pointer recovery fields.
- `build_via_table()` and `clean_via_table()` allocate/populate/free VIA SGD descriptor tables used by PCM DMA.
- PCM operation tables split by silicon path: `snd_via686_*_ops`, `snd_via8233_playback_ops`, `snd_via8233_multi_ops`, and `snd_via8233_capture_ops`.
- PCI entry points are `snd_via82xx_probe()`, `__snd_via82xx_probe()`, `snd_via82xx_create()`, and `via82xx_driver`.

## Control Flow

Probe creates an ALSA card, classifies the PCI ID and revision as VIA686, VIA8233, or VIA8233A-compatible behavior, and applies DXS policy from module options or `dxs_allowlist`. `snd_via82xx_create()` enables the PCI device, requests regions and IRQ, saves legacy config, initializes locks and AC-link state with `snd_via82xx_chip_init()`, and enables PCI bus mastering.

After hardware setup, `snd_via82xx_mixer_new()` creates an AC'97 bus and mixer, applies AC'97 quirks, and configures slot usage for non-686 chips. The probe then creates the correct PCM topology: VIA686 gets one duplex PCM; VIA8233-class devices get four DXS playbacks plus capture and a second multichannel/capture PCM; VIA8233A gets multichannel/capture and optional DXS3 SPDIF playback. Misc setup adds capture-source, SPDIF, DXS/PCM volume, MPU-401, and gameport controls as applicable.

At runtime, PCM open selects rate constraints based on DXS mode, shared playback/capture rate locks, AC'97 capabilities, and SPDIF state. HW params build the SGD table. Prepare writes table pointers and per-chip format/rate registers. Trigger starts, pauses, stops, or terminates the DMA channel by writing VIA channel control registers. Interrupt handlers read `VIA_REG_SGD_SHADOW`, acknowledge FLAG/EOL bits, update software positions, and call `snd_pcm_period_elapsed()`. Pointer callbacks translate hardware table/count state into ALSA frames with recovery for unexpected positions.

Suspend resets all active channel engines, suspends AC'97, and saves VIA823x SPDIF/capture routing. Resume reinitializes AC-link, restores legacy or VIA823x routing, resumes AC'97, resets channels, and returns the card to D0.

## Dependencies

The file depends on Linux PCI, I/O port access, interrupts, module parameters, delays, slab allocation, optional gameport support, and ALSA core PCM/control/info APIs. It uses ALSA AC'97, MPU-401 UART, DMA buffer helpers, PCM channel maps, TLV controls, and PCI quirk lookup. Hardware-facing dependencies include VIA PCI config registers, AC-link readiness bits, VIA SGD channel registers, and AC'97 codec rate/SPDIF capabilities.

## Integration Points

The driver registers as a `pci_driver` for VIA audio PCI IDs and binds an ALSA `snd_card` to `pci_set_drvdata()`. It integrates with ALSA PCM devices, AC'97 mixer controls, procfs diagnostics via `snd_card_ro_proc_new("via82xx")`, optional raw MIDI through `snd_mpu401_uart_new()`, optional gameport registration, and system PM through `snd_via82xx_pm`.

## Risks

The driver has many hardware-specific branches where revision misclassification can expose the wrong PCM topology or DMA status mask. DXS policy is quirk-driven; incorrect defaults can force bad sample-rate behavior or broken VRA/SRC use. Descriptor table construction and pointer recovery depend on exact period sizes and register semantics. Interrupt handling must acknowledge only relevant channel bits and avoid losing period events. Legacy MIDI/gameport setup modifies PCI config registers and must restore saved values on teardown.

## Test and Build Signals

Build coverage requires `CONFIG_SND_VIA82XX`, AC'97, PCI, and optional `CONFIG_GAMEPORT` combinations. Runtime signals include successful PCI probe, AC'97 codec readiness, creation of expected PCM devices per revision, stable playback/capture at constrained rates, working DXS volume/SPDIF controls, no lost or repeated period interrupts, clean suspend/resume, and `/proc/asound/.../via82xx` register dumps matching live hardware.
