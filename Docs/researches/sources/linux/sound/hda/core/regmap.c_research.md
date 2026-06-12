# Research: sources/linux/sound/hda/core/regmap.c

## Purpose
`regmap.c` maps HD-audio verbs into Linux regmap pseudo-register accesses. It provides cached read/write/update helpers for standard nonvolatile codec state while preserving power-management behavior.

## Important APIs/Data Structures
Exports include `snd_hdac_regmap_init()`, `snd_hdac_regmap_exit()`, `snd_hdac_regmap_add_vendor_verb()`, `snd_hdac_regmap_write_raw()`, `snd_hdac_regmap_read_raw()`, `snd_hdac_regmap_update_raw()`, `snd_hdac_regmap_update_raw_once()`, and `snd_hdac_regmap_sync()`. The central data structure is `hda_regmap_cfg`, with custom readable/writeable/volatile callbacks and raw `reg_read`/`reg_write` operations.

## Control Flow
Reads and writes classify verbs, keep codec power up when needed, add the codec address to the command, and call `snd_hdac_exec_verb()`. Special paths handle stereo amp pseudo-registers, coefficient index/data pairs, asymmetric power-state reads, multi-byte digital/config writes, and fake mute bits. Raw helper APIs lock `codec->regmap_lock`, use regmap if present, and retry with explicit PM power-up on `-EAGAIN`.

## Dependencies
The file depends on Linux regmap, runtime PM helpers on `struct hdac_device`, HDA verb constants, `snd_array` storage for vendor verbs, and local verb execution declarations from `local.h`.

## Integration Points
Codec drivers initialize this regmap during HD-audio device setup, add vendor verbs they want cached, use raw helpers for codec setup, and call sync on resume. Legacy HDA code relies on `update_raw_once()` to seed cached values only once.

## Risks
Only a subset of verbs is supported, and the mapping assumes GET/SET verb symmetry except for explicit special cases. Cache/coefficient behavior depends on `codec->cache_coef`. Power failures may return `-EAGAIN` or be ignored for lazy cache writes. Incorrect readable/writeable classification can either lose state on resume or write volatile hardware state unexpectedly.

## Test/Build Signals
Build requires regmap and HDA core. Runtime signals include successful codec initialization, correct mixer state restore after suspend/resume, no unexpected verb failures in debug logs, and stable behavior with codecs using stereo amps, coefficients, and vendor verbs.
