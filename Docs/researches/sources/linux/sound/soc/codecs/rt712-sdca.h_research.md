# Research: sources/linux/sound/soc/codecs/rt712-sdca.h

## Purpose
This header defines private state, RT712 SDCA hardware constants, function/entity/control IDs, channel IDs, rate indices, variant enums, and public prototypes shared by the integrated RT712 SDCA component and SoundWire transport drivers.

## Important APIs/data structures
`struct rt712_sdca_priv` is the central device context with regmaps, component pointers, SoundWire slave, bus params, init flags, jack work, locks, interrupt status, hardware/version IDs, optional DMIC flag, and FU mute shadow state. `struct rt712_dmic_kctrl_priv` describes channelized DMIC controls. Enums define DAI IDs, jack-detect source, hardware IDs for RT712/713/716/717, and version IDs VA/VB. Public APIs are `rt712_sdca_init()`, `rt712_sdca_io_init()`, and `rt712_sdca_jack_detect()`.

## Control flow
The header has no executable code. Its definitions drive runtime flow in the C files: version IDs select VA/VB initialization, hardware IDs gate amplifier programming, SDCA function/entity/control macros form register addresses, and function-status bits determine which SDCA function blocks need initialization after reset.

## Dependencies
It includes Linux PM, regmap, SoundWire, SoundWire type definitions, ASoC, and workqueue headers. It is used by `rt712-sdca.c`, `rt712-sdca-sdw.c`, and the standalone DMIC driver for shared constants.

## Integration points
The component file uses these definitions for controls, DAPM routes, jack detection, stream setup, and version-specific initialization. The SoundWire transport file uses the private state for interrupts, PM, and status updates. The DMIC files reuse shared RT712 SDCA function/entity/rate constants.

## Risks
Raw hardware IDs and SDCA entity values are central to routing and initialization; incorrect values can misprogram jack, mic-array, or amplifier paths. The private structure is shared across transport and component code, so changes to flags, locks, or interrupt-status fields must preserve concurrency assumptions.

## Test/build signals
Compile signals are successful inclusion by all RT712 SDCA files and matching prototypes. Runtime signals include correct hardware/version detection, proper optional DMIC registration, valid SDCA control addressing, jack/button operation, and expected stream routing for all registered DAIs.
