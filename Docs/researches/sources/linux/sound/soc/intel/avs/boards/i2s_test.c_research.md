# Research: sources/linux/sound/soc/intel/avs/boards/i2s_test.c

## Purpose
Implements a dummy-codec AVS I2S loopback/test machine driver for verifying SSP/TDM paths.

## Important APIs/data structures
The file centers on `avs_create_dai_link()` and `avs_i2s_test_probe()`. It uses dummy codec components, AVS string formatting, and `avs_mach_singular_ssp()/avs_mach_singular_tdm()` validation helpers.

## Control flow
Probe validates that exactly one SSP and one TDM slot are present in machine data, constructs a card name that includes the port and slot, builds a no-PCM BE DAI link to a dummy codec, and registers the card.

## Dependencies
Depends on board-selection parsing of the `i2s_test` module parameter, ASoC dummy codec support, and AVS I2S CPU DAI naming conventions.

## Integration points
`board_selection.c` creates these devices only when the `i2s_test=` module parameter is supplied. The resulting platform device binds to `avs_i2s_test` and registers an AVS I2S component for the selected SSP mask.

## Risks
Invalid user-supplied SSP or TDM values are rejected in probe, but unsupported hardware loopback wiring can still produce a card that cannot pass audio. The code checks dummy codec fields, relying on `snd_soc_dummy_dlc` being initialized.

## Test/build signals
Build requires `SND_SOC_INTEL_AVS_MACH_I2S_TEST`. Runtime validation is card creation for each requested `sspNtdmM` pair and successful loopback/SSP traffic in the topology path.
