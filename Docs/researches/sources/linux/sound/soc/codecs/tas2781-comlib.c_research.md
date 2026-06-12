# Research: sources/linux/sound/soc/codecs/tas2781-comlib.c

## Purpose

`tas2781-comlib.c` contains transport-independent common helpers for TAS2563/TAS2781-family drivers. It provides channel-aware register read/write wrappers and cleanup helpers for DSP firmware/program/config data and driver mutex state.

## Important APIs and Data Structures

- Exported register APIs are `tasdevice_dev_read()`, `tasdevice_dev_bulk_read()`, `tasdevice_dev_write()`, and `tasdevice_dev_bulk_write()`.
- Each register API calls the transport-provided `tas_priv->change_chn_book()` before using `regmap_read()`, `regmap_bulk_read()`, `regmap_write()`, or `regmap_bulk_write()`.
- Cleanup helpers include `tasdev_dsp_prog_blk_remove()`, `tasdev_dsp_prog_remove()`, `tasdev_dsp_cfg_blk_remove()`, and `tasdev_dsp_cfg_remove()`.
- Exported teardown APIs are `tasdevice_dsp_remove()` and `tasdevice_remove()`.

## Control Flow

Register access validates that the channel index is less than `tas_priv->ndev`, switches the channel/book using the callback supplied by transport code, then accesses the page/register portion through regmap. Invalid channels log an error and return failure where implemented.

DSP cleanup walks firmware program and configuration arrays, frees per-block data, frees block arrays, and frees the top-level programs/configs. `tasdevice_dsp_remove()` releases the current firmware object and nulls `tas_priv->fmw`; `tasdevice_remove()` destroys `codec_lock`.

## Dependencies

The file depends on regmap, firmware, GPIO/interrupt/OF headers, device logging, slab allocation, and `sound/tas2781.h`. It depends on transport-specific initialization to populate `tasdevice_priv` callbacks and regmap fields.

## Integration Points

The I2C common library and any other TAS2781 transport use these exported helpers for channel-aware register access. Firmware parsing/loading code uses the same helpers to write blocks and later calls teardown helpers during codec removal.

## Risks

Channel validation is slightly inconsistent: bulk-read invalid-channel paths log but do not explicitly set `ret` to `-EINVAL`. Register access correctness depends on `change_chn_book()` preserving transport state. Firmware cleanup must match parser allocation shapes or risk leaks/double-free mistakes.

## Test and Build Signals

Build signals include successful symbol exports and linkage with TAS2781 users. Runtime signals include correct per-channel reads/writes, no stale book/page accesses, invalid channel errors being visible, firmware memory released on remove, and mutex destruction occurring after all users are stopped.
