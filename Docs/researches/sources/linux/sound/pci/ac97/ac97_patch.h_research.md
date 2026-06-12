# Research: sources/linux/sound/pci/ac97/ac97_patch.h

## Purpose

`ac97_patch.h` is the private helper header for AC'97 patch code. It provides compact mixer-control macros, the AC'97 enum descriptor, and static declarations for helper functions implemented in the surrounding AC'97 codec code. It lets `ac97_patch.c` describe codec-specific controls without repeating `struct snd_kcontrol_new` boilerplate.

## Important APIs/Data Structures

- `AC97_SINGLE_VALUE()` packs register, left/right shift, mask, and invert into `private_value`.
- `AC97_PAGE_SINGLE_VALUE()` extends that packed value with a page flag and page number.
- `AC97_SINGLE()`, `AC97_PAGE_SINGLE()`, and `AC97_DOUBLE()` create ALSA mixer control templates backed by `snd_ac97_info_volsw()`, `snd_ac97_get_volsw()`, and `snd_ac97_put_volsw()`.
- `struct ac97_enum` stores one enum control definition: register, left/right shifts, mask, and text table.
- `AC97_ENUM_DOUBLE()`, `AC97_ENUM_SINGLE()`, and `AC97_ENUM()` create enum-backed controls using the AC'97 enum callbacks.
- Static declarations expose generic controls and helpers such as `snd_ac97_controls_3d`, `snd_ac97_controls_spdif`, `snd_ac97_cnew()`, control rename/remove/swap helpers, bit probing, and PM restore helpers.

## Control Flow

This header has no executable control flow by itself. Its macros are expanded by `ac97_patch.c` into static `struct snd_kcontrol_new` entries. Later, patch build functions pass those entries to `snd_ac97_cnew()` or `snd_ctl_new1()`, and the ALSA control core invokes the referenced info/get/put callbacks at runtime.

For enum controls, `AC97_ENUM()` stores a pointer to `struct ac97_enum` in `private_value`. The generic enum callbacks recover that descriptor and translate user-visible enum indexes to AC'97 register bits.

## Dependencies

- Depends on ALSA control types such as `struct snd_kcontrol_new`, `struct snd_kcontrol`, `struct snd_ctl_elem_info`, and `struct snd_ctl_elem_value`.
- Depends on `struct snd_ac97` and generic AC'97 helper functions from the local AC'97 implementation.
- Uses AC'97 patch code conventions for `private_value` bit packing; callers must keep shifts and masks within the expected ranges.

## Integration Points

- Included directly by `ac97_patch.c`.
- Bridges codec-specific patch tables to generic AC'97 mixer callbacks implemented outside this header.
- PM declarations integrate codec patch resume hooks with generic status and IEC958 restore logic when `CONFIG_PM` is enabled.

## Risks

- The packed `private_value` format is implicit. A shift, mask, invert, or page field outside the intended width can silently corrupt callback behavior.
- The header declares helpers as `static`, so it is meant for inclusion in the same compilation unit context as their definitions. Moving declarations without the corresponding definitions would break compilation.
- `AC97_ENUM()` casts a pointer to `unsigned long`; this depends on the control callback interpreting it consistently.

## Test/Build Signals

- Build signal is successful compilation of AC'97 patch code with no missing static declarations or struct layout mismatches.
- Runtime signal is mixer controls created from these macros reporting correct type, range, and get/put behavior.
- Page-specific controls should be checked on codecs that use `AC97_PAGE_SINGLE()` to ensure page selection does not affect unrelated registers.
