# Research: sources/linux/sound/core/pcm_misc.c

## Purpose

`pcm_misc.c` provides PCM format and rate utility routines for the ALSA core and drivers. It encodes metadata for every `snd_pcm_format_t`, including logical width, physical width, endianness, signedness, and silence pattern, and exposes helper APIs for format classification, size calculations, silence filling, and rate-mask conversions.

## Important APIs/Data Structures

- `struct pcm_format_data` stores `width`, `phys`, endian marker, signedness marker, and an 8-byte silence pattern.
- `pcm_formats[]` maps `SNDRV_PCM_FORMAT_*` values to their metadata. It covers integer, float, IEC958, mu-law/a-law, ADPCM, G723, DSD, packed 3-byte formats, and partially defined special/MPEG/GSM formats.
- `snd_pcm_format_signed()`, `snd_pcm_format_unsigned()`, `snd_pcm_format_linear()`, `snd_pcm_format_little_endian()`, and `snd_pcm_format_big_endian()` classify formats.
- `snd_pcm_format_width()`, `snd_pcm_format_physical_width()`, and `snd_pcm_format_size()` compute bit and byte sizes.
- `snd_pcm_format_silence_64()` returns the canonical silence pattern, while `snd_pcm_format_set_silence()` fills a buffer with that pattern.
- `snd_pcm_hw_limit_rates()` derives `rate_min` and `rate_max` from `hw->rates`.
- `snd_pcm_rate_to_rate_bit()`, `snd_pcm_rate_bit_to_rate()`, and `snd_pcm_rate_mask_intersect()` convert and combine rate masks, including special `CONTINUOUS` and `KNOT` handling.

## Control Flow

Most helpers validate the format number with `valid_format()` and then return metadata from `pcm_formats[]`, using `-EINVAL` or `NULL` for invalid or underspecified formats. `snd_pcm_format_set_silence()` special-cases signed or one-byte samples as a `memset()` and uses fixed-width copy loops for unsigned multi-byte or DSD-style nonzero silence patterns.

Rate helpers iterate over `snd_pcm_known_rates`, which is defined in `pcm_native.c`, to translate between bit positions and sample-rate values. `snd_pcm_rate_mask_intersect()` first sanitizes masks so `CONTINUOUS` dominates, `KNOT` means arbitrary discrete rates, and otherwise performs a normal bit intersection.

## Dependencies

This file depends on ALSA public PCM definitions and the private `pcm_local.h` declaration of `snd_pcm_known_rates`. It uses kernel export infrastructure so these helpers are available to drivers and other ALSA modules.

## Integration Points

- `pcm_lib.c` uses format width and silence helpers for channel info, FIFO-size conversion, and playback silence filling.
- `pcm_native.c` uses format physical width while deriving sample/frame bits and while refining hardware constraints by format.
- Low-level drivers can call the exported helpers to validate hardware formats, compute DMA byte sizes, fill silence buffers, or derive rate ranges from masks.
- `snd_pcm_rate_mask_intersect()` is GPL-exported for shared rate-capability negotiation.

## Risks

- Metadata table entries for partially defined formats intentionally have zero widths or unknown signedness/endian markers; callers must preserve the `-EINVAL` paths.
- `snd_pcm_format_size()` multiplies `samples * phys_width / 8` without an explicit overflow guard, so callers should pass bounded sample counts derived from validated buffers.
- Silence patterns are format-specific; incorrect metadata can produce audible DC offsets or invalid DSD silence.
- Rate mask handling treats `CONTINUOUS` and `KNOT` as broad capabilities, so using ordinary bit intersection without sanitization would be wrong.

## Test/Build Signals

Build signals are normal ALSA core compilation and exported symbol resolution for drivers. Runtime tests should cover all common integer formats, packed 24/20/18-bit formats, DSD silence filling, invalid format rejection, `snd_pcm_hw_limit_rates()` on populated and empty masks, and rate-mask intersections involving `SNDRV_PCM_RATE_CONTINUOUS`, `SNDRV_PCM_RATE_KNOT`, and fixed-rate masks.
