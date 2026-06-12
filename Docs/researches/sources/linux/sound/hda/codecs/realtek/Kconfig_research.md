# Research: sources/linux/sound/hda/codecs/realtek/Kconfig

## Purpose
Defines Kconfig symbols for Realtek HD-audio codec support and individual ALC codec driver modules.

## Important APIs/Data Structures
- `menuconfig SND_HDA_CODEC_REALTEK` gates all Realtek codec options.
- `SND_HDA_CODEC_REALTEK_LIB` is an internal tristate library symbol selecting `SND_HDA_GENERIC`, `SND_HDA_GENERIC_LEDS`, and `SND_HDA_SCODEC_COMPONENT`.
- Individual tristate symbols include `SND_HDA_CODEC_ALC260`, `ALC262`, `ALC268`, `ALC269`, `ALC662`, `ALC680`, `ALC861`, `ALC861VD`, `ALC880`, and `ALC882`.

## Control Flow
There is no runtime control flow. Configuration choices enable the shared Realtek library and per-codec objects; individual codec options default to `y` under the Realtek menu and are user-visible mainly with `CONFIG_EXPERT`.

## Dependencies
- Each individual codec option depends on `INPUT` and selects the Realtek library.
- The Realtek library selects generic HDA parser, generic LED support, and smart-codec component support.
- The enclosing `if SND_HDA_CODEC_REALTEK` block hides individual symbols unless Realtek codec support is enabled.

## Integration Points
- Pairs with `sources/linux/sound/hda/codecs/realtek/Makefile`, which maps these symbols to the Realtek library object and per-codec modules.
- Controls whether the ALC260/262/268 files in this work item are built.

## Risks
- All per-codec symbols default to enabled when Realtek support is selected, so build coverage is broad but kernel size can grow unless expert users disable unused codecs.
- Hidden expert prompts mean most users configure the aggregate Realtek option rather than individual codec drivers.
- Dependency on `INPUT` is required for jack/input event integration; missing it disables per-codec build choices.

## Test/Build Signals
- Build signal: enabling `SND_HDA_CODEC_REALTEK` with defaults should build the Realtek library and all listed ALC codec objects.
- Configuration signal: `SND_HDA_CODEC_REALTEK_LIB` must be selected by any enabled ALC codec symbol.
- Expert configuration signal: with `CONFIG_EXPERT`, individual ALC codec modules can be disabled and their Makefile objects should disappear.
