# Research: sources/linux/include/sound/simple_card.h

## Purpose
This header defines the compact platform-data style description for ASoC simple-card drivers. It names the card and endpoints and carries the basic DAI format and CPU/codec DAI settings.

## Important APIs and Data Structures
`struct simple_util_info` contains `name`, `card`, `codec`, `platform`, `daifmt`, and embedded `simple_util_dai` descriptions for CPU and codec sides. The header includes the ASoC core and `simple_card_utils.h`.

## Control Flow
A board or driver can provide `simple_util_info` to describe a simple CPU-to-codec link. The simple-card implementation combines the names, DAI format, and CPU/codec DAI settings with the utility helpers that parse or initialize clocks, TDM slots, and ASoC link fields.

## Dependencies
The header depends on ASoC core types and the simple-card utility data structures. It deliberately keeps only the minimal simple-card specific data and delegates most parsing/setup contracts to `simple_card_utils.h`.

## Integration Points
It is the user-facing data contract for simple-card platform setups and integrates with simple-card utility functions that produce `snd_soc_card` and `snd_soc_dai_link` structures.

## Risks
Name fields are plain string pointers and must remain valid for the driver lifetime. `daifmt` must use the ASoC DAI format bit layout expected by `soc-dai.h`. CPU and codec DAI settings must be mutually compatible.

## Test and Build Signals
Build signals include simple-card users compiling with ASoC core and utility headers. Runtime signals include correct card naming, endpoint matching, DAI format setup, and successful PCM creation for the simple CPU-codec link.
