# Research: sources/linux/include/sound/sdca_asoc.h

## Purpose
This header declares helpers that translate SDCA function descriptions into ASoC components, controls, DAPM widgets/routes, DAIs, PCM constraints, and hardware-parameter programming.

## Important APIs/Data Structures
Macros `SDCA_SINGLE_Q78_TLV` and `SDCA_DOUBLE_Q78_TLV` create mono/stereo mixer controls for 7.8 fixed-point volume registers. APIs include `sdca_asoc_count_component`, DAPM/control/DAI population helpers, `sdca_asoc_populate_component`, `sdca_asoc_set_constraints`, `sdca_asoc_free_constraints`, `sdca_asoc_get_port`, `sdca_asoc_hw_params`, and Q7.8 volume get/put callbacks.

## Control Flow
An SDCA codec driver counts required ASoC objects for a function, allocates component/DAI/control/DAPM storage, populates those objects from SDCA function metadata, sets PCM constraints at stream startup, resolves the SDCA port for a DAI, and programs hardware parameters during hw_params.

## Dependencies
The header forward-declares device, regmap, SDCA function data, ALSA control, PCM, and ASoC types. The macros depend on ASoC mixer-control definitions and ALSA control access constants in includer context.

## Integration Points
This is the ASoC-facing layer above SDCA discovery. It connects SDCA firmware/function metadata and regmap access to normal ASoC component, DAI, DAPM, and mixer-control registration.

## Risks
The Q7.8 macros create compound-literal `soc_mixer_control` private values; their use must match normal static control initialization patterns. Count and populate phases must agree on object counts. Constraint allocation/free must be balanced per stream.

## Test/Build Signals
Build signals are SDCA ASoC codec users compiling. Runtime signals include correct ASoC component registration, DAPM graph creation, mixer controls with sane Q7.8 values, PCM constraint enforcement, port resolution, and hw_params programming.
