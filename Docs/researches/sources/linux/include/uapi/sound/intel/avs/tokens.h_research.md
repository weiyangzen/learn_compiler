# Research: sources/linux/include/uapi/sound/intel/avs/tokens.h

## Purpose
This header reserves topology token IDs for Intel AVS audio DSP topologies. The values are parsed from ALSA topology private data and converted into firmware pipeline/module configuration.

## Important APIs/Data Structures
The central API is `enum avs_tplg_token`, which groups token IDs for manifest, library, pipeline, module, pin, copier, copier gateway, peak volume, mux, up/down mixer, and ASRC properties.

## Control Flow
Topology loading reads vendor tuples, matches tuple token IDs against `avs_tplg_token`, and fills AVS driver structures. The header itself has no executable flow; it is the numeric contract between topology blobs and kernel parser code.

## Dependencies
It is a pure UAPI enum header with no nontrivial include dependency beyond the C compiler and the ALSA topology ecosystem that emits matching token numbers.

## Integration Points
The values must align with AVS topology authoring tools, firmware expectations, and the Intel AVS ASoC topology parser. Kcontrol and DAPM graph setup depend on these IDs remaining stable.

## Risks
Token renumbering or reuse would silently corrupt parsed topology data. Missing validation in consumers could interpret a valid token in the wrong context.

## Test/Build Signals
Compile coverage comes from AVS topology parser builds. Runtime signals are successful topology load, expected module graph creation, and firmware accepting generated pipeline configuration.
