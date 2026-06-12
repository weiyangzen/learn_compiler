# Research: sources/linux/sound/pci/ice1712/vt1720_mobo.c

## Purpose

`vt1720_mobo.c` provides minimal Envy24PT/Envy24HT motherboard support for VT1720-based boards such as Albatron K8X800 Pro II, Chaintech ZNF3/9CJS, and Shuttle SN25P. It supplies codec counts, VT1720 mode selection, synthetic EEPROM data, and card-info entries.

## Important APIs/Data Structures

- `k8x800_init()` marks the device as `ice->vt1720`, sets six DACs and two ADCs for the VT1616 codec, and leaves a FIXME for the WM8728 codec.
- `k8x800_add_controls()` is a no-op placeholder for possible VT1616 quirks.
- `k8x800_eeprom[]` and `sn25p_eeprom[]` define synthetic EEPROM configuration for AC-link, GPIO, and S/PDIF differences.
- `snd_vt1720_mobo_cards[]` exports card-info records for five motherboard subvendor IDs.

## Control Flow

The shared ICE1724 driver matches a subvendor and calls the table entry's `chip_init`. All entries use `k8x800_init()`, then `build_controls` returns success without adding extra controls. The parent driver uses the per-entry EEPROM image when hardware EEPROM data is absent or overridden.

## Dependencies

The file depends on ICE1712/Envy24HT core definitions, EEPROM field constants, ALSA core includes, and board IDs from `vt1720_mobo.h`. No external codec helper is used in this file.

## Integration Points

`snd_vt1720_mobo_cards[]` is consumed by the parent Envy24HT registration code. `ice->vt1720`, `ice->num_total_dacs`, and `ice->num_total_adcs` are the relevant state communicated to common PCM/mixer setup. The EEPROM arrays encode the AC-link and GPIO contract for these boards.

## Risks

The implementation is intentionally sparse: VT1616 quirks and WM8728 support are marked unfinished. Several board entries share identical initialization, which may hide board-specific differences. The Shuttle SN25P entry sets `eeprom_size` from `k8x800_eeprom` while using `sn25p_eeprom`; the arrays are currently the same length, so changing one without the other would be risky.

## Test/Build Signals

Build validation is successful linkage of the exported card table. Runtime signals include matching the five subvendor IDs, registering six-output/two-input VT1720 devices, correct AC-link operation from the synthetic EEPROM image, and no missing-control errors despite the no-op control builder.
