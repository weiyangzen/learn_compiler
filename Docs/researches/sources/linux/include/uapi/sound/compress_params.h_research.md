# Research: sources/linux/include/uapi/sound/compress_params.h

## Purpose
This header defines codec identifiers, profile/mode/format bitmasks, encoder/decoder option structures, codec capability descriptors, and `struct snd_codec` for ALSA compressed offload.

## Important APIs and Data Structures
Top-level limits include `MAX_NUM_CODECS`, `MAX_NUM_CODEC_DESCRIPTORS`, `MAX_NUM_BITRATES`, and `MAX_NUM_SAMPLE_RATES`. Codec IDs cover PCM, MP3, AMR, AAC, WMA, RealAudio, Vorbis, FLAC, IEC61937, G.723.1, G.729, bespoke, ALAC, APE, and raw Opus. The header defines profile, mode, stream-format, channel-mode, and rate-control masks for those codecs.

Codec-specific options include `snd_enc_wma`, `snd_enc_vorbis`, `snd_enc_real`, `snd_enc_flac`, `snd_enc_generic`, `snd_dec_flac`, `snd_dec_wma`, `snd_dec_alac`, `snd_dec_ape`, and `snd_dec_opus`. These are collected in `union snd_codec_options`. Capability reporting uses `snd_codec_desc_src` and `snd_codec_desc`; actual stream configuration uses `struct snd_codec`.

## Control Flow
Compressed-offload clients first query codec descriptors, select a compatible codec/profile/mode/format/rate/channel combination, populate `struct snd_codec`, and pass it through `SNDRV_COMPRESS_SET_PARAMS` from `compress_offload.h`. Drivers advertise one or more descriptors when combinations are not freely mixable.

## Dependencies
It includes `linux/types.h` and is included by `compress_offload.h`. The definitions derive from OpenMAX-style concepts and rely on packed, 4-byte-aligned structures to make the codec parameter ABI portable.

## Integration Points
This file is the codec vocabulary for ALSA compressed offload. It connects media frameworks and libasound clients to DSP drivers that need exact codec profiles, stream formats, bitrates, PCM format acceleration hints, and codec-specific decoder/encoder options.

## Risks
Profiles/modes/formats are bitmasks while codec IDs are linear values; mixing those semantics can produce invalid configurations. Many fields may be ignored by decoders or encoders depending on codec. Opus mapping supports constrained channel mappings only. The `SND_AUDIOCODEC_MAX` macro must be updated when new linear codec IDs are appended.

## Test and Build Signals
Tests should verify structure packing/alignment, compile with `compress_offload.h`, and round-trip capability descriptors into valid `snd_codec` selections. Codec-specific tests should cover AAC raw versus ADTS descriptors, IEC61937 modes, FLAC/ALAC/APE decoder options, and raw Opus channel-map validation.
