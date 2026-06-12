# Research: sources/linux/include/uapi/sound/snd_sst_tokens.h

## Purpose
This UAPI header enumerates Intel SST/Skylake topology token IDs used by topology manifests and widget private data.

## Important APIs/Data Structures
The central structure is `enum SKL_TKNS`, which defines tokens for UUIDs, block layout, pin properties, module instance/resource data, pipe parameters, PCM formats, capabilities, libraries, power modes, DMA buffer sizes, pipe configs, manifest module resources/interfaces, A-state tables, and format config indexes.

## Control Flow
Topology parsers read tuples tagged with these token IDs and fill driver-side module, pipe, resource, interface, and manifest structures. The header has no runtime code; it defines the parse vocabulary.

## Dependencies
It has no include dependencies in this file, but the values reference enums and concepts from `skl-tplg-interface.h` and the ASoC topology tuple format.

## Integration Points
It integrates with Intel SST/Skylake ASoC topology files, firmware manifests, and topology parser code that maps token IDs to fields.

## Risks
The misspelled `SKL_TKL_U32_D0I3_CAPS` is ABI-preserved and aliased, so cleanup can break old blobs. Token value gaps and `SKL_TKN_MAX` must not be treated as dense validation for all historical values.

## Test/Build Signals
Signals include topology parse success, correct module manifest population, and preserved acceptance of older topology files using the typo token.
