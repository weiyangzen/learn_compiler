# Research: sources/linux/include/sound/soc-card.h

## Purpose
This header declares ASoC card-level lifecycle, locking, jack, PCI subsystem ID, driver-data, and codec-DAI lookup helpers for `struct snd_soc_card`.

## Important APIs and Data Structures
`enum snd_soc_card_subclass` defines lockdep subclasses for root card locking. Inline helpers lock and unlock the card mutex, optionally with root subclassing. Public APIs include card kcontrol lookup, jack creation, suspend/resume pre/post hooks, probe/late-probe/remove, bias-level callbacks, DAI link add/remove, and codec DAI lookup. PCI-specific inline helpers set and get subsystem vendor/device IDs when `CONFIG_PCI` is enabled, with harmless fallbacks otherwise. Driver-data helpers wrap `card->drvdata`.

## Control Flow
Card registration and runtime code lock the card, probe it, create jacks and controls, run suspend/resume callbacks, adjust bias levels, and manage dynamic DAI links. Machine drivers can store private data on the card and optionally annotate PCI subsystem IDs for card naming or quirk handling.

## Dependencies
The header depends on `struct snd_soc_card`, `struct snd_soc_dai_link`, jack pin/gpio structures, DAPM bias levels, mutex/lockdep support, and optional PCI configuration. These structures are supplied through the ASoC core headers.

## Integration Points
It is a thin card-level API used by ASoC core code and machine drivers. It complements the larger card structure in `soc.h` and jack definitions in `soc-jack.h`.

## Risks
Card mutex helpers require a valid initialized card mutex. PCI fallback helpers return `-ENOTSUPP` when PCI support is absent, so callers must not assume subsystem IDs are always available. Dynamic DAI link add/remove must be synchronized with card runtime state.

## Test and Build Signals
Build signals include ASoC card users compiling with and without PCI. Runtime signals include successful card probe/remove, correct jack creation, bias-level transitions, suspend/resume sequencing, and no lockdep warnings around card mutex nesting.
