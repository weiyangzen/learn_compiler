# Research: sources/linux/sound/hda/codecs/side-codecs/cs35l56_hda.h

## Purpose

`cs35l56_hda.h` defines the shared per-device state and public entry points for CS35L56-family HDA side-codec bus bindings. It is the contract between the I2C/SPI wrappers and the common CS35L56 HDA implementation.

## Important APIs and Data Structures

- `struct cs35l56_hda` embeds `struct cs35l56_base`, HDA codec pointer, DSP work item, amp index/count, firmware naming fields, `struct cs_dsp`, playback/suspend flags, ASP TX mask, ALSA control pointers, and optional debugfs root.
- `cs35l56_hda_from_base()` converts a `struct cs35l56_base *` back to the containing HDA object.
- `cs35l56_hda_pm_ops` is declared for bus drivers.
- `cs35l56_hda_common_probe()` starts shared initialization after a bus wrapper has allocated state and regmap.
- `cs35l56_hda_remove()` tears down common state.

## Control Flow

The header has no driver control flow of its own. Bus wrappers allocate `struct cs35l56_hda`, fill `base.dev` and `base.regmap`, then call `cs35l56_hda_common_probe()`. The common code stores runtime state in this structure and uses the inline container helper from callbacks that receive only `struct cs35l56_base`.

## Dependencies

It depends on Linux device, GPIO, regulator, workqueue, container macros, Cirrus DSP firmware headers, and `<sound/cs35l56.h>`. It forward-declares `struct dentry` for debugfs-only storage.

## Integration Points

The structure is shared by the I2C binding, SPI binding, common HDA driver, calibration/debugfs callbacks, runtime PM callbacks, and HDA component callbacks. Its `codec` and control pointers connect side-codec state to the parent HDA codec card.

## Risks

Because the bus wrappers allocate this object and common code assumes fields such as `base.dev` and `base.regmap` are initialized, incomplete wrapper setup can fail deep in common probe. The `index` and `num_amps` fields are central to component binding and firmware naming. The `playing` and `suspended` booleans coordinate asynchronous playback/PM behavior and must stay consistent across callbacks.

## Test and Build Signals

Build signals include both bus wrappers including this header without duplicate definitions and exported common symbols matching these declarations. Runtime signals include successful container conversions from calibration callbacks, valid PM ops assignment by bus drivers, and correct state preservation across bind, playback, suspend, resume, and remove.
