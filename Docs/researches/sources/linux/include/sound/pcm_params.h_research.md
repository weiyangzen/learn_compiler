# Research: sources/linux/include/sound/pcm_params.h

## Purpose
This header provides helper APIs for querying and refining ALSA PCM hardware parameters. It focuses on mask parameters, interval parameters, selected-value extraction, and convenience accessors for common hw_params fields.

## Important APIs/Data Structures
Top-level APIs are `snd_pcm_hw_param_first`, `snd_pcm_hw_param_last`, `snd_pcm_hw_param_value`, and `snd_pcm_hw_params_bits`. Mask helpers include `snd_mask_none`, `any`, `empty`, `min`, `max`, `set`, `set_format`, `reset`, range operations, `leave`, `intersect`, `eq`, `copy`, `test`, `single`, and refine helpers. Interval helpers include `snd_interval_any`, `none`, `checkempty`, `empty`, `single`, `value`, `min`, `max`, `test`, `copy`, `setinteger`, and `eq`. Parameter accessors include `params_access`, `params_format`, `params_subformat`, `params_period_bytes`, `params_width`, `params_physical_width`, and `params_set_format`.

## Control Flow
During hw_params negotiation, drivers and PCM core refine masks and intervals until each relevant parameter has an acceptable range or single value. Callers then extract selected values such as access, format, period bytes, width, and physical width for hardware programming.

## Dependencies
The header includes `sound/pcm.h` and depends on PCM hw_params masks/intervals, format helpers, bit scanning, `memset`, and `memcmp`.

## Integration Points
PCM drivers, ASoC components, HDA helpers, and constraint code use these inline helpers while validating or applying hardware parameters.

## Risks
Mask helper bounds assume `SNDRV_MASK_BITS` values; passing out-of-range enum values can index past the mask. Interval open/closed endpoints are subtle and can reject valid single values if mishandled. Refinement helpers return positive/zero/negative status, so callers must distinguish changed from error.

## Test/Build Signals
Build signals are PCM users compiling. Runtime signals include successful hw_params negotiation, correct format/rate/channel selection, meaningful `-EINVAL` on impossible constraints, and accurate period/buffer byte calculations.
