# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-vbi-gen.c

## Purpose
`vivid-vbi-gen.c` generates synthetic VBI payloads for raw and sliced VBI capture: closed captions, WSS, teletext, and time-of-day packets.

## Important APIs/Data Structures
Exports are `vivid_vbi_gen_raw()` and `vivid_vbi_gen_sliced()`. Internal helpers encode WSS, teletext, closed-caption raw waveforms, parity, time-of-day packets, and teletext rows. Key data is `struct vivid_vbi_gen_data` containing 25 sliced VBI entries and a time-of-day packet.

## Control Flow
`vivid_vbi_gen_sliced()` clears current data, then for 625/50 standards emits teletext rows and WSS, while for 525/60 emits line-21 closed-caption data and periodic time-of-day bytes. `vivid_vbi_gen_raw()` walks the sliced entries, maps each line/field into the raw VBI buffer according to the requested raw format, and calls the appropriate raw encoder.

## Dependencies
It depends on bitops/parity, time APIs, string helpers, V4L2 VBI constants, and the VBI generator header.

## Integration Points
`vivid-vbi-cap.c` calls sliced generation for capture buffers and raw conversion for raw VBI output. VBI loopback may override selected generated sliced entries before raw conversion.

## Risks
Line and field mapping is standards-specific and easy to break. Raw waveform generation uses integer resampling rates and fixed signal levels, so sample-rate assumptions matter. Time-of-day packets vary with current time and timezone, making exact output nondeterministic.

## Test/Build Signals
Runtime validation includes decodable CC text sequences, WSS aspect bits, teletext rows, correct raw buffer line placement, and both interlaced/noninterlaced raw VBI modes.
