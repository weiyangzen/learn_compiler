# Research: sources/linux/sound/soc/tegra/tegra210_peq.h

## Purpose
This header defines the Tegra210 PEQ register map, RAM field constants, coefficient sizes, and public helper prototypes used by the OPE driver.

## Important APIs/Data Structures
The register constants cover PEQ reset, clock gate, status, config, gain RAM control/data, and shift RAM control/data. Config fields include active/bypass mode and biquad stage count.

The RAM constants define read/write, address-init, sequential-access, and address-mask bits. `TEGRA210_PEQ_MAX_BIQUAD_STAGES` is 12, `TEGRA210_PEQ_MAX_CHANNELS` is 8, and per-channel gain/shift array sizes include pre/post values around per-stage data.

The public functions initialize the child regmap, initialize controls/defaults, and save/restore RAM contents.

## Control Flow
There is no executable flow in the header. Its constants define the loops in `tegra210_peq.c`: eight channels, gain RAM entries of `2 + stages * 5`, and shift RAM entries of `2 + stages`.

## Dependencies
The header includes platform device, regmap, and ASoC component declarations. It is included by both PEQ and OPE code.

## Integration Points
OPE calls these prototypes during probe, component initialization, and runtime PM. The parameter sizes are also used in `struct tegra210_ope` to allocate PEQ save buffers.

## Risks
Changing PEQ size macros changes ABI-like expectations inside OPE's private state and ALSA control payload counts. The header exposes RAM sizes but not a typed PEQ state structure, so save/restore correctness depends on callers passing correctly sized arrays.

## Test/Build Signals
Compile checks should include `tegra210_ope.c` because it embeds arrays sized by these macros. Unit-style validation should verify gain and shift control counts align with the hardware RAM layout.
