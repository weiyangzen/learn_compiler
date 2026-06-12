# Research: sources/linux/sound/soc/codecs/cs35l56-test.c

## Purpose
This file defines KUnit tests for CS35L56 firmware identity selection and SoundWire expansion-property parsing. It verifies system-name derivation, firmware suffix/fallback selection across SoundWire and non-SoundWire devices, SSIDExV2 vendor variant handling, and on-chip speaker-ID GPIO property parsing.

## Important APIs/Data Structures
- `struct cs35l56_test_priv` stores the faux device, driver private data, SSIDExV2 fixture string, and flags proving stubbed on-chip speaker-ID functions were called.
- `struct cs35l56_test_param` provides silicon type/revision and speaker-ID GPIO/pull parameter cases.
- Tests exercise KUnit-exported `cs35l56_get_firmware_uid()`, `cs35l56_set_fw_name()`, `cs35l56_set_fw_suffix()`, and `cs35l56_process_xu_properties()`.
- KUnit static stubs replace `cs_amp_devm_get_vendor_specific_variant_id`, `cs_amp_test_hooks->get_efi_variable`, `cs35l56_configure_onchip_spkid_pads`, and `cs35l56_read_onchip_spkid`.
- Two suites are registered: `snd-soc-cs35l56-test-soundwire` and `snd-soc-cs35l56-test-not-soundwire`.

## Control Flow
Each test initializes a faux device and a minimal `struct cs35l56_private`, `snd_soc_component`, and card. SoundWire tests additionally allocate a dummy `sdw_peripheral` to trigger SoundWire-specific branches. Firmware-name tests set PCI SSID, `cirrus,firmware-uid` software-node properties, name prefixes, speaker IDs, or SSIDExV2 EFI content, then assert the generated `dsp.system_name`, `dsp.fwf_suffix`, and `fallback_fw_suffix`. On-chip speaker-ID tests build a software-node tree representing the SDCA function expansion subproperties and confirm parsed GPIO and pull arrays. Additional tests verify `cs35l56_set_fw_name()` reads on-chip GPIOs only when no speaker ID has already been resolved.

## Dependencies
The tests depend on KUnit resource/action helpers, KUnit static stubs, faux devices, software nodes, EFI test hooks from `cs-amp-lib`, SoundWire types, ASoC component/card helpers, and the CS35L56 KUnit-visible exports.

## Integration Points
The file validates behavior implemented in `cs35l56.c` and shared speaker-ID functions in `cs35l56-shared.c`. It is a direct consumer of `EXPORT_SYMBOL_IF_KUNIT` and `KUNIT_STATIC_STUB_REDIRECT` hooks, so it documents which internal naming and property-parsing paths are intentionally testable.

## Risks
The tests use minimal manually allocated ASoC structures, so they cover string-selection logic but not full component registration, DSP power-up, regmap I/O, PM, or audio streaming. Fixture correctness depends on software-node shape matching the ACPI SDCA expansion-property convention. SSIDExV2 behavior depends on cs-amp-lib test hooks being present.

## Test/Build Signals
Passing KUnit suites indicate firmware UID/name/suffix behavior is stable for SoundWire, I2C/SPI-style, B0 legacy SoundWire, vendor SSIDExV2, and on-chip speaker-ID property cases. Build requires KUnit, exported-for-KUnit symbols, and the `SND_SOC_CS_AMP_LIB` and `SND_SOC_CS35L56_SHARED` namespaces.
