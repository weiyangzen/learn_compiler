# Research: sources/linux/sound/soc/codecs/hdac_hda.h

## Purpose
Defines the private data and DAI IDs used by the older HDAC-HDA ASoC extension driver.

## Important APIs/Data Structures
The DAI ID enum assigns IDs for analog, digital, alternate analog, four HDMI DAIs, and `HDAC_DAI_ID_NUM`. `struct hdac_hda_pcm` stores stream tags and HDA format values for playback/capture. `struct hdac_hda_priv` stores the associated `struct hda_codec`, per-DAI PCM state array, display power requirement flag, and device index for optional patch firmware. The public function `snd_soc_hdac_hda_get_ops()` returns extended bus ops.

## Control Flow
This header has no executable control flow. Its IDs control switch statements and array indexing in `hdac_hda.c`, especially DAI-to-PCM matching and per-direction stream state storage.

## Dependencies
Requires HDA codec and HD-audio extended bus types from including source files. It is consumed by `hdac_hda.c` and by any bus glue retrieving the exported ops.

## Integration Points
The private data structure is installed as component driver data and then used by DAI callbacks, component probe/remove, and channel/format setup. The DAI ID values must match the static DAI arrays in `hdac_hda.c`.

## Risks
`pcm[HDAC_DAI_ID_NUM]` relies on all DAI IDs being compact and less than the sentinel. Adding or reordering IDs requires synchronized updates to DAI arrays and name-matching logic. The header does not provide helper accessors, so users must preserve these invariants manually.

## Test/Build Signals
Compilation of `hdac_hda.c` confirms enum and structure compatibility. Runtime signals are valid array indexing by DAI ID, successful stream-tag/format storage, and returned bus ops used by HDAC attach paths.
