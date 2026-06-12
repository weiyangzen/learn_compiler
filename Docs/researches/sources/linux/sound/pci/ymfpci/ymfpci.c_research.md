# Research: sources/linux/sound/pci/ymfpci/ymfpci.c

## Purpose

`ymfpci.c` is the PCI probe and legacy-device setup layer for Yamaha DS-1 family ALSA cards: YMF724, YMF740, YMF744, and YMF754 variants. It handles module parameters, PCI ID matching, card naming, legacy FM/MPU/gameport resource programming, creation of core YMFPCI hardware state, and registration of PCM, mixer, timer, MIDI, and OPL3 interfaces.

## Important APIs and Data Structures

- Module parameters include per-card `index`, `id`, `enable`, `fm_port`, `mpu_port`, optional `joystick_port`, and `rear_switch`.
- `snd_ymfpci_ids[]` maps supported Yamaha PCI device IDs to this driver.
- `snd_ymfpci_create_gameport()` and `snd_ymfpci_free_gameport()` manage optional gameport setup when gameport support is reachable.
- `__snd_card_ymfpci_probe()` is the main probe body; `snd_card_ymfpci_probe()` wraps it with `snd_card_free_on_error()`.
- The implementation functions it calls are declared in `ymfpci.h`: `snd_ymfpci_create()`, `snd_ymfpci_pcm()`, `snd_ymfpci_pcm_spdif()`, `snd_ymfpci_mixer()`, `snd_ymfpci_pcm_4ch()`, `snd_ymfpci_pcm2()`, and `snd_ymfpci_timer()`.

## Control Flow

Probe uses a static device index to select module parameter array entries and skip disabled cards. It allocates an ALSA card with embedded `struct snd_ymfpci`, derives user-facing model names from the PCI device ID, and initializes legacy control words. For YMF744/754, auto FM/MPU ports can come from PCI resources and are written to PCI base registers. For older chips, only selected legacy FM/MPU addresses are accepted and encoded into the extended legacy control word.

The probe saves the old legacy control value, writes new legacy control/config words, and calls `snd_ymfpci_create()` to enable the hardware, map registers, request IRQ, load firmware, allocate control banks, initialize AC3/effects, and create proc diagnostics. It then creates primary PCM, SPDIF PCM, AC'97 mixer, optional rear/direct-recording PCMs for codecs with secondary DAC, and the hardware timer.

If MPU or FM resources were reserved, probe instantiates an integrated MPU-401 UART or OPL3 hwdep, disabling the corresponding legacy enable bit if creation fails. Optional gameport setup happens last. Successful probe registers the ALSA card, stores PCI driver data, and advances the static card index.

## Dependencies

The file depends on Linux PCI/module/init support, ALSA core, MPU-401, OPL3, initval, and `ymfpci.h`. Optional gameport behavior depends on `SUPPORT_JOYSTICK`, which is controlled in the header by `CONFIG_GAMEPORT` reachability. It also depends on PCI config registers for DSXG legacy routing.

## Integration Points

The file registers `ymfpci_driver` with the PCI core. It integrates the lower-level YMFPCI implementation with ALSA card registration, raw MIDI, OPL3 hwdep, optional gameport, PCM/mixer/timer device creation, and PM through `snd_ymfpci_pm`.

## Risks

Legacy FM, MPU, and joystick routing is chip-generation-specific; invalid port encoding can leave resources reserved but unusable or program unsupported addresses. The static device index must stay in sync with successful/disabled probes. Card longname is formatted before `snd_ymfpci_create()` fills final IRQ/register values, so user-visible naming relies on later state consistency. Optional resource failures are intentionally non-fatal, but the driver must clear legacy enable bits when subdevice creation fails.

## Test and Build Signals

Build signals include successful `CONFIG_SND_YMFPCI` compilation with and without gameport support. Runtime signals include matching all supported Yamaha PCI IDs, firmware-backed core creation, primary/SPDIF PCM devices, AC'97 mixer, timer registration, optional 4-channel/direct capture devices when `AC97_EI_SDAC` is present, working MPU/OPL3 when requested, and correct restoration of legacy registers on card free.
