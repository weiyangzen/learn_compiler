# Research: sources/linux/sound/hda/codecs/side-codecs/tas2781_hda.h

## Purpose

`tas2781_hda.h` defines the shared HDA-facing state, calibration constants, ALSA control-construction macros, vendor catalog IDs, and exported helper prototypes used by TAS2781 I2C and SPI side-codec drivers.

## Important APIs and Data Structures

- `TASDEV_UEFI_CALI_REG_ADDR_FLG` marks calibration-register-address nodes in EFI calibration blobs.
- `TASDEV_CALIB_N` is the number of calibration registers handled by shared calibration code.
- `ACARD_SINGLE_RANGE_EXT_TLV()` builds card-interface volume controls using ASoC `soc_mixer_control` private data.
- `ACARD_SINGLE_BOOL_EXT()` builds card-interface boolean controls.
- `enum device_catlog_id` identifies Dell, HP, Lenovo, and other vendor calibration GUID categories.
- `struct tas2781_hda` stores the device pointer, TAS private state, DSP/profile control pointers, catalog ID, and bus-private HDA state pointer.
- Prototypes expose calibration, removal, and profile/program/config control callbacks.

## Control Flow

The header itself only provides macro expansion and declarations. Bus drivers allocate `struct tas2781_hda`, assign `priv`, `dev`, `hda_priv`, and `catlog_id`, then use the declared helpers during component bind, firmware completion, control registration, calibration save, and remove.

## Dependencies

It depends on ALSA control definitions from `<sound/asound.h>` and on external definitions for `struct tasdevice_priv`, `struct snd_kcontrol`, `struct snd_ctl_elem_info`, `struct snd_ctl_elem_value`, `struct component_ops`, and EFI GUIDs supplied by included users and kernel headers.

## Integration Points

The control macros are used by both TAS I2C and SPI HDA bindings to create ALSA card controls. The shared structure connects bus-specific private state to common TAS firmware/calibration logic. The exported function prototypes are implemented in `tas2781_hda.c` and imported by transport modules through `SND_HDA_SCODEC_TAS2781`.

## Risks

The control macros instantiate compound `struct soc_mixer_control` objects through `private_value`; callers must use them in static control definitions where the storage lifetime is valid. `hda_priv` is untyped, so I2C and SPI users must cast it consistently. Vendor catalog IDs influence EFI GUID choice, so wrong assignment can silently miss calibration data.

## Test and Build Signals

Build signals include successful macro expansion in both transport drivers and matching exported helper definitions. Runtime signals include valid control creation, correct private-data casts, successful vendor-specific calibration lookup, and bus drivers using `tas2781_hda_remove()` for consistent teardown.
