# Research: sources/linux/sound/soc/tegra/tegra_asoc_machine.h

## Purpose
This header exposes the shared data contract for Tegra board-level ASoC machine drivers. It lets codec-specific machine modules reuse the common Tegra probe and jack/DAPM initialization code.

## Important APIs/data structures
`struct tegra_asoc_data` is the per-compatible policy object. It contains the MCLK-rate callback, optional codec platform-device name, headphone jack label, card pointer, codec MCLK ID, GPIO polarity quirk, and feature flags controlling common widgets, controls, sound ops, jack types, HP jack support, and AC97 setup. `struct tegra_machine` is runtime state: PLLA clocks, cached base/MCLK values, selected policy, optional GPIOs, and pointers to shared jack resources. The prototypes are `tegra_asoc_machine_probe()` and `tegra_asoc_machine_init()`.

## Control flow
The header has no executable flow. Its structures are populated by codec-specific files before calling the shared probe path. During card init, `tegra_asoc_machine_init()` reads flags from `tegra_asoc_data` and stores mutable state in `tegra_machine`.

## Dependencies
The file forward-declares clock, GPIO, platform, card, runtime, jack, and jack-GPIO types to avoid pulling in full ASoC and kernel headers. Actual users must include the appropriate Linux and ASoC headers before dereferencing these types.

## Integration points
`tegra_wm8903.c` and `tegra_wm8962.c` provide their own `tegra_asoc_data` and call the common helpers. `tegra_asoc_machine.c` defines many additional instances using the same data contract. The card pointer links static card templates to dynamic platform-device probe.

## Risks
Because `struct tegra_asoc_data` stores a mutable `snd_soc_card *`, users must avoid sharing templates across incompatible simultaneous devices. Feature flags must match codec expectations; enabling common sound ops without a valid `mclk_rate` would break `hw_params()`. Optional GPIO pointers in `tegra_machine` can be NULL and must remain guarded.

## Test/build signals
Compilation validates all users against this interface. Runtime validation comes from successful machine-driver probe, card registration, and jack/DAPM behavior for codec-specific users. ABI-sensitive changes should be tested by rebuilding all Tegra machine drivers that include this header.
