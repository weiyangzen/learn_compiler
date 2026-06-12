# Research: sources/linux/sound/hda/codecs/side-codecs/cs35l41_hda_property.c

## Purpose

`cs35l41_hda_property.c` supplies board-specific ACPI property and GPIO fixups for CS35L41 HDA amplifiers. It covers systems whose firmware lacks `_DSD`, has incomplete GPIO mappings, or reports an incorrect boost topology, then fills `struct cs35l41_hda` hardware configuration so the common CS35L41 HDA driver can initialize safely.

## Important APIs and Data Structures

- `struct cs35l41_config` describes subsystem-ID-specific amp count, boost type, channel order, GPIO CRS indices, and internal boost parameters.
- `cs35l41_config_table[]` is the large subsystem ID table for generic `_DSD` injection/override.
- `cs35l41_add_gpios()` constructs ACPI driver GPIO mappings for reset, speaker ID, and optional SPI chip select GPIOs.
- `generic_dsd_config()` applies the table-driven configuration, handles SPI/I2C index assignment, speaker ID lookup, GPIO acquisition, channel indexing, and boost configuration.
- `hp_i2c_int_2amp_dual_spkid()`, `lenovo_legion_no_acpi()`, and `missing_speaker_id_gpio2()` handle special platform layouts.
- `struct cs35l41_prop_model` and `cs35l41_prop_model_table[]` dispatch by HID and optional subsystem ID.
- `cs35l41_add_dsd_properties()` is the exported entry point declared in the companion header.

## Control Flow

The public entry point searches `cs35l41_prop_model_table[]` for a HID/subsystem match and invokes the matching fixup function. Generic handling first finds the `cs35l41_config` row matching `cs35l41->acpi_subsystem_id`, verifies that `cs35l41->dacpi` matches the physical ACPI companion, and checks whether `_DSD` already exists. If no `_DSD` exists, it installs driver GPIO mappings with `devm_acpi_dev_add_driver_gpios()`.

For SPI devices, the code derives `cs35l41->index` from the serial instance ID and can replace the second amp chip-select GPIO when only two amps are present and no `_DSD` already defines `cs-gpios`. For I2C, it maps addresses into logical amp indices, with four-amp systems using addresses `0x40` through `0x43`. It then acquires reset GPIOs, reads speaker ID, assigns speaker position and channel duplicate index, and fills `hw_cfg` for internal or external boost.

Special handlers bypass the generic table for legacy Lenovo CLSA0100/CLSA0101 systems, HP dual speaker-ID designs, and systems missing only a speaker-ID GPIO mapping.

## Dependencies

The file depends on ACPI device properties, ACPI GPIO mappings, GPIO descriptors, SPI helpers, string matching, and CS35L41 HDA definitions such as `struct cs35l41_hda`, `struct cs35l41_hw_cfg`, `cs35l41_hda_parse_acpi()`, `cs35l41_get_speaker_id()`, bus selector values, and boost/GPIO function constants.

## Integration Points

This is a policy layer used by the CS35L41 HDA common probe when standard firmware data is absent or wrong. Its output is stored directly in `cs35l41->index`, `channel_index`, `speaker_id`, `reset_gpio`, `cs_gpio`, and `hw_cfg`, which downstream hardware initialization, firmware naming, and component binding depend on. It also interacts with ACPI firmware by adding temporary driver GPIO mappings.

## Risks

Most behavior is subsystem-ID keyed, so a wrong table row can swap channels, select the wrong boost mode, or use invalid GPIO CRS indices. The code intentionally refuses to add reset/speaker/CS mappings over existing `_DSD`, which protects firmware data but means bad existing `_DSD` may remain partially unfixable. SPI chip-select manipulation supports only a narrow two-amp case. Speaker ID and channel index logic depend on amp count and address ordering matching board wiring.

## Test and Build Signals

Build signals include ACPI, GPIO, SPI, and CS35L41 HDA symbols resolving. Runtime signals include `Adding DSD properties` logs for matched subsystem IDs, successful GPIO mapping and descriptor acquisition, correct amp indices for I2C and SPI, expected speaker ID values, valid `hw_cfg`, and no warnings about unsupported CS updates or preexisting `_DSD` on machines that require injected mappings.
