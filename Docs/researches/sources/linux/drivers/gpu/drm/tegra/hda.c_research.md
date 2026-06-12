# Research: sources/linux/drivers/gpu/drm/tegra/hda.c

## Purpose
`hda.c` parses HDMI HDA codec format words into a normalized Tegra HDMI audio format structure. It is a small compatibility helper between HDA register semantics and the HDMI audio programming path.

## Important APIs/data structures
The exported function is `tegra_hda_parse_format(unsigned int format, struct tegra_hda_format *fmt)`. It fills `pcm`, `sample_rate`, `bits`, and `channels` based on HDA `AC_FMT_*` bit fields from `<sound/hda_verbs.h>`.

## Control flow
The parser first identifies PCM versus non-PCM, chooses a 44.1 kHz or 48 kHz base, applies multiplier and divisor fields, decodes sample width, and converts encoded channels from `n - 1` to a count. Invalid bit-depth encodings trigger `WARN()` and fall back to 8 bits.

## Dependencies
This file depends on HDA verb format macros and `WARN()` from Linux bug handling. It shares `struct tegra_hda_format` with `hda.h`.

## Integration points
`hdmi.c` calls `tegra_hda_parse_format()` from the HDMI interrupt handler when the HDA codec writes a valid scratch format. The parsed result drives audio clock recovery setup, infoframes, and source selection in the HDMI encoder.

## Risks
The sample-rate adjustment uses integer arithmetic in the expression `sample_rate *= (mul + 1) / (div + 1)`, so divisors larger than multipliers can reduce the factor to zero rather than performing fractional scaling. This may reflect legacy assumptions or a bug risk for uncommon HDA formats. Invalid bit-depth encodings only warn and proceed with 8 bits.

## Test/build signals
Tests should feed representative HDA format words for 44.1/48 kHz families, multipliers/dividers, PCM/non-PCM, channel counts, and bit depths. Runtime signals appear through HDMI audio reconfiguration after `INT_CODEC_SCRATCH0`.
