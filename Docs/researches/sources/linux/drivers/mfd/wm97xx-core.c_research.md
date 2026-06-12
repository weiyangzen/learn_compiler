# Research: sources/linux/drivers/mfd/wm97xx-core.c

## Purpose
This file is the AC97 MFD core for Wolfson WM9705, WM9712, and WM9713 devices. It identifies the AC97 codec, creates an AC97-backed regmap with chip-specific defaults, prepares shared platform data, and registers child devices for the audio codec and touchscreen portions.

## Important APIs/Data Structures
- `struct wm97xx_priv` stores the regmap, compatibility `snd_ac97` object, device pointer, and shared `wm97xx_platform_data`.
- `wm97xx_readable_reg()` and `wm97xx_writeable_reg()` define common AC97 register access policy, with vendor ID registers read-only.
- `wm9705_regmap_config`, `wm9712_regmap_config`, and `wm9713_regmap_config` provide 16-bit AC97 register maps with stride 2 and Maple cache.
- `wm9705_cells`, `wm9712_cells`, and `wm9713_cells` register chip-specific codec child names plus the common `wm97xx-ts` touchscreen child.
- `wm97xx_ac97_driver` binds AC97 vendor IDs to `wm97xx_ac97_probe()` and `wm97xx_ac97_remove()`.

## Control Flow
Module init registers an AC97 codec driver. Probe allocates private data, creates a compatibility `snd_ac97` wrapper, stores driver data, logs the vendor ID, fills platform data with the AC97 object and optional battery data, selects the regmap config and MFD cells by vendor ID, attaches the same platform data to each cell, creates an AC97 regmap, and registers the child devices with `devm_mfd_add_devices()`. Remove releases the AC97 compatibility object.

## Dependencies
- AC97 codec bus and compatibility APIs from sound headers.
- Kernel MFD, regmap, device, module, and slab APIs.
- WM97xx public headers provide platform data passed to children.
- `regmap_ac97_default_volatile()` supplies default AC97 volatility, with WM9712 adding `AC97_REC_GAIN` as volatile.

## Integration Points
- Binds exact vendor IDs `0x574d4c05`, `0x574d4c12`, and `0x574d4c13`.
- Child names `wm9705-codec`, `wm9712-codec`, `wm9713-codec`, and `wm97xx-ts` are the handoff points to codec and touchscreen drivers.
- Optional board platform data from `snd_ac97_codec_get_platdata()` contributes battery platform data to children.
- The shared `wm97xx_platform_data` gives children the AC97 compatibility object and regmap.

## Risks
- The `mfd_cell` arrays are static and probe mutates their `platform_data` and `pdata_size`; multiple concurrent devices of the same type would share those array entries.
- Any failure after `snd_ac97_compat_alloc()` must release the compatibility object, which is handled by the error path but remains a key cleanup invariant.
- AC97 register readability/writeability is shared across variants; variant-specific invalid registers may still appear accessible if covered by broad AC97 ranges.
- Child devices depend on stable platform-data lifetime and on the parent releasing the AC97 compatibility object only after children are gone.

## Test/Build Signals
- Build signal is successful registration through `snd_ac97_codec_driver_register()` at module init.
- Probe should log `wm97xx core found` with the AC97 vendor ID and create the expected codec and touchscreen child devices.
- Runtime validation should include regmap reads/writes through AC97, child codec binding, touchscreen binding, and cleanup on probe failure and remove.
