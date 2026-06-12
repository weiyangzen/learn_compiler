# Research: sources/linux/sound/pci/ice1712/se.c

## Purpose

`se.c` implements board-specific support for ONKYO WAVIO SE-90PCI and SE-200PCI Envy24HT cards. SE-90PCI is mostly fixed-function stereo output, while SE-200PCI has custom control paths for WM8740, WM8766, and WM8776 converters plus mixer controls for playback volume, capture source, AGC, and AFL bypass.

## Important APIs/Data Structures

- `struct se_spec` stores per-control cached channel values in `vol[8]`.
- WM8766 helpers bit-bang a 3-wire serial interface over GPIO16/17/18 and manage 6-channel surround DAC volume/rate setup.
- WM8776 helpers use `snd_vt1724_write_i2c()` at address `0x34` for ADC/DAC volume, input selector, AFL, AGC, and register defaults.
- `struct se200pci_control` and `se200pci_cont[]` define ALSA mixer-control metadata, target codec, type, channel, enum members, and control name.
- `se200pci_add_controls()` builds controls from `se200pci_cont[]` using custom info/get/put callbacks and TLV scales.
- `se_init()`, `se_add_controls()`, and `snd_vt1724_se_cards[]` are the board-driver entry points.

## Control Flow

The parent ICE1724 driver calls `se_init()` for matching subvendors. It allocates `se_spec`; for SE-90PCI it marks the card as VT1720-style with two DACs and no ADCs. For SE-200PCI it sets eight DACs and two ADCs, initializes the WM8740 no-op path, writes default sequences to WM8766 and WM8776, and installs `se200pci_set_pro_rate()` as the sample-rate callback.

`se_add_controls()` only adds controls for SE-200PCI. Each mixer write updates the cached `se_spec` value, validates enum bounds where needed, and dispatches through `se200pci_cont_update()` to the appropriate WM8766 or WM8776 register writes. Rate changes update only the WM8766 MCLK register because WM8740 and WM8776 are documented as self-adjusting or fixed for this board.

## Dependencies

The file depends on ICE1712/Envy24HT core types, GPIO save/restore and I2C helpers, ALSA control and TLV APIs, Linux delay/slab helpers, and the board IDs in `se.h`.

## Integration Points

`snd_vt1724_se_cards[]` supplies subvendor entries and synthetic EEPROM images to the shared driver. `ice->gpio.set_pro_rate` connects SE-200PCI rate changes into the parent clock path. `ice->spec` holds mixer state used by ALSA control callbacks.

## Risks

WM8766 serial writes manipulate raw GPIO direction/mask/state and must restore GPIO status correctly. Mixer `put` callbacks mask user volume to 8 bits but still rely on ALSA info bounds for user-facing limits. SE-90PCI intentionally has no software codec controls, so adding generic controls could expose nonfunctional hardware. The comments note one WM8776 reset path is unreliable, so defaults are written manually.

## Test/Build Signals

Build signals include successful compilation with ALSA TLV/control APIs and ICE1724 helpers. Runtime signals include distinct card registration for SE-90PCI and SE-200PCI, expected SE-200PCI mixer controls with TLV dB scales, working capture-source/AGC/AFL changes, stable 96/192 kHz playback after WM8766 MCLK changes, and no GPIO corruption after serial writes.
