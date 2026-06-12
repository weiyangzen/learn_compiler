# Research: sources/linux/sound/soc/meson/meson-codec-glue.h

## Purpose
Declares the Meson codec-glue helper API used by glue codecs that pass stream constraints from input DAIs to output DAIs.

## Important APIs/data structures
Defines `struct meson_codec_glue_input` with `params` and `fmt`, plus declarations for input data lookup, input `hw_params`, `set_fmt`, DAI probe/remove, and output startup.

## Control flow
No executable flow is present. The header establishes the lifecycle: input DAI probe allocates state, input ops fill it, output startup consumes it, and input remove frees it.

## Dependencies
Includes `<sound/soc.h>` for ASoC stream and DAI types. Consumers must also include PCM parameter support where they call the helpers.

## Integration points
Included by Meson glue drivers such as `g12a-toacodec.c` and `g12a-tohdmitx.c`, and implemented by `meson-codec-glue.c`.

## Risks
Because state is associated with DAI DMA data, consumers must not overwrite that data for another purpose. Signature changes must be reflected in all glue codecs.

## Test/build signals
Build catches declaration/definition mismatches and missing ASoC types. Runtime coverage is indirect through the glue codec drivers' codec-to-codec link startup.
