# Research: sources/linux/sound/pci/oxygen/xonar_dg.h

## Purpose
This header defines Xonar DG/DGX GPIO constants, mixer selection enums, CS4245 shadow operation enum, model-private state, callback prototypes, and the exported `model_xonar_dg`.

## Important APIs/Data Structures
GPIO macros identify magic, headphone detect, input route, headphone rear relay, and output enable bits. Capture/playback enums define source and destination indexes used by mixer controls. `struct dg` stores a CS4245 register shadow, selected output, per-source input volumes, and selected input source.

## Control Flow
The header has no executable flow. It declares the functions used across `xonar_dg.c`, `xonar_dg_mixer.c`, and `oxygen.c`.

## Dependencies
It includes `oxygen.h` so the prototypes can reference `struct oxygen` and ALSA PCM parameter types.

## Integration Points
`oxygen.c` selects `model_xonar_dg` for Xonar DG/DGX IDs. `xonar_dg_mixer.c` defines that model and mixer controls, while `xonar_dg.c` provides hardware callbacks declared here.

## Risks
The enum values are used as array indexes in `struct dg.input_vol`; changes must keep the array size and mixer controls synchronized. GPIO bit errors can change physical routing and output-enable behavior.

## Test/Build Signals
Build signals include no prototype or enum mismatch between the DG source files. Runtime signals include correct model selection and valid mixer state indexing.
