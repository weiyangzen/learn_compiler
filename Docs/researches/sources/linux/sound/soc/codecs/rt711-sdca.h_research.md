# Research: sources/linux/sound/soc/codecs/rt711-sdca.h

## Purpose
This header defines the private state, register addresses, SDCA entity/control IDs, bit masks, sample-rate indices, enums, and public prototypes used by the RT711 SDCA SoundWire codec implementation.

## Important APIs/data structures
`struct rt711_sdca_priv` is the central per-device state. It stores both byte and MBQ regmaps, the ASoC component, SoundWire slave, bus params, initialization flags, jack pointer, delayed jack/button work, calibration and IRQ locks, jack source/type, cached SDCA interrupt status, hardware version, function-unit mute shadows, and a GE mode override. The header declares `rt711_sdca_io_init()`, `rt711_sdca_init()`, and `rt711_sdca_jack_detect()`, and defines `RT711_AIF1/RT711_AIF2` plus jack-detect source and hardware-version enums.

## Control flow
The header itself has no executable flow. Its constants encode the control flow used by the C files: vendor indexed registers use NID plus index pairs, SDCA controls are addressed by function/entity/control/channel tuples, and jack handling distinguishes JD sources and detected modes. The init path fills `rt711_sdca_priv`; SoundWire status handling calls the declared I/O initialization routine; component jack logic calls the declared detection routine.

## Dependencies
The header includes Linux PM, regmap, SoundWire, SoundWire type definitions, ASoC, and workqueue headers. It depends on SDCA register-address macros from the SoundWire headers indirectly through users of the constants.

## Integration points
`rt711-sdca.c` consumes almost every private field and macro, while the SoundWire bus glue uses the exported init and I/O init prototypes. Machine drivers and ASoC core interact indirectly through the component and DAI structures built from these declarations.

## Risks
Most definitions are raw hardware constants, so incorrect values can silently break power sequencing, jack detection, stream formatting, or interrupt routing. The private state includes concurrency flags and locks; changing field semantics requires matching updates in both the component file and SoundWire transport file.

## Test/build signals
Compile-time signals are successful inclusion by `rt711-sdca.c` and the matching SoundWire glue without missing prototypes or duplicate macro definitions. Runtime validation comes from correct SDCA register access, jack detection, supported sample-rate programming, and cache/PM behavior in the implementation files that use these constants.
