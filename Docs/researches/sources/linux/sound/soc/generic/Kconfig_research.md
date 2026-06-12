# Research: sources/linux/sound/soc/generic/Kconfig

## Purpose
`Kconfig` defines selectable generic ASoC machine/component drivers: simple-card utilities, simple-card, audio graph card, audio graph card2, a card2 custom sample, and a test component.

## Important APIs/Data Structures
- `config SND_SIMPLE_CARD_UTILS` is a tristate helper selected by card drivers.
- `config SND_SIMPLE_CARD` selects the utility helper and enables simple sound-card support.
- `config SND_AUDIO_GRAPH_CARD` depends on OF, selects utilities, and enables OF graph-card support.
- `config SND_AUDIO_GRAPH_CARD2` depends on OF and selects utilities for the newer graph-card2 driver.
- `config SND_AUDIO_GRAPH_CARD2_CUSTOM_SAMPLE` depends on graph-card2.
- `config SND_TEST_COMPONENT` depends on OF.

## Control Flow
Kconfig has no runtime control flow. During configuration, selected symbols decide which objects the Makefile builds and which drivers can be registered.

## Dependencies
- OF support is required for graph-card and test-component options.
- Simple-card and graph-card drivers select `SND_SIMPLE_CARD_UTILS`.

## Integration Points
- Drives `sources/linux/sound/soc/generic/Makefile` object inclusion.
- Exposes generic ASoC drivers to kernel configuration menus under `"Generic drivers"`.

## Risks
- Typos in help text do not affect build but can confuse users.
- Missing dependencies here can allow invalid build combinations or hide required helpers.

## Test/Build Signals
- Build signals are correct object inclusion for each `CONFIG_SND_*` symbol.
- Configuration tests should enable each symbol as built-in and module where supported.
