# Research: sources/linux/include/dt-bindings/sound/meson-aiu.h

## Purpose
Defines device-tree audio binding constants for Amlogic Meson AIU interface constants. The constants encode codec options, DAI IDs, routing selectors, clock roles, or hardware modes used by sound-card and codec nodes.

## Important APIs/data structures
The public API is 10 preprocessor constants. Main namespaces are `CPU_I2S`, `CPU_SPDIF`, `AIU_CPU`, `AIU_HDMI`, `AIU_ACODEC`; representative constants are `AIU_CPU`, `AIU_HDMI`, `AIU_ACODEC`, `CPU_I2S_FIFO`, `CPU_SPDIF_FIFO`, `CPU_I2S_ENCODER`, `CPU_SPDIF_ENCODER`, `CTRL_I2S`, `CTRL_PCM`, `CTRL_OUT`. There are no C structs or callable functions.

## Control flow
There is no executable control flow. The constants are selected in DTS or included driver code, compiled into numeric cells, and interpreted by the matching subsystem driver at probe or configuration time.

## Dependencies
Self-contained preprocessor header with only include guards and macro definitions; no runtime library or kernel object dependency is introduced by including it.

## Integration points
Integrated through codec, DAI, and sound-card device-tree properties. ALSA SoC drivers use the constants to map declarative hardware descriptions to register fields or DAI indexes.

## Risks
The numeric assignments are part of the device-tree ABI. Renumbering, reusing, or deleting constants can break existing DTS blobs; adding values must preserve existing IDs and driver table alignment.

## Test/build signals
Build signals are successful preprocessing by DTS and C consumers, with undefined-macro errors catching missing includes or misspelled constants. Runtime signals are provider-driver probe success and correct hardware behavior when the referenced IDs are exercised.
