# Research: sources/linux/sound/soc/intel/avs/board_selection.c

## Purpose
Selects and registers AVS ASoC board platform devices after the PCI AVS driver has discovered HDA, DMIC, and I2S endpoints. It maps ACPI IDs, DMI quirks, NHLT endpoint presence, and module parameters into machine-driver instances and topology filenames.

## Important APIs/data structures
Key globals are `i2s_test`, `obsolete_card_names`, per-platform `snd_soc_acpi_mach` arrays, `struct avs_acpi_boards`, and the exported `avs_register_all_boards()` / `avs_unregister_all_boards()` entry points. Helper APIs include `avs_register_board_pdata()`, `avs_register_dmic_board()`, `avs_register_i2s_boards()`, `avs_register_hda_boards()`, and debugfs-only `avs_register_probe_board()`.

## Control flow
`avs_register_all_boards()` registers probe, DMIC, I2S-test, ACPI-selected I2S, and HDA boards in sequence, logging failures but returning success to keep partial audio enumeration possible. I2S selection first verifies NHLT SSP endpoints, matches the PCI device ID to an ACPI machine table, checks ACPI device presence and optional DMI quirks, validates SSP counts, then creates a platform device with `avs_mach_pdata`. HDA board creation iterates detected codecs and generates a vendor-specific topology filename.

## Dependencies
Depends on ACPI/NHLT, DMI, PCI IDs, HDA codec lists, ASoC ACPI machine descriptors, and AVS helpers from `avs.h`, `debug.h`, `pcm.h`, and `utils.h`. It also depends on component registration helpers such as `avs_register_i2s_component()`, `avs_register_dmic_component()`, and `avs_register_hda_component()`.

## Integration points
Called from `core.c` probe work after codec probing, firmware boot, and NHLT acquisition. The spawned platform devices bind to the board drivers in `boards/*.c` through names such as `avs_rt5682`, `avs_dmic`, and `avs_hdaudio`. The topology filenames selected here must match firmware/topology packaging.

## Risks
Endpoint detection is highly table-driven, so missing ACPI IDs, UID mismatches, DMI quirks, or SSP masks can silently skip intended boards. The `i2s_test` module parameter bypasses normal ACPI matching and can create invalid routes if the user supplies unsupported SSP/TDM slots. `avs_register_i2s_board()` mutates `mach->pdata`, so static table entries must not be treated as immutable after registration.

## Test/build signals
Build coverage comes from `SND_SOC_INTEL_AVS` plus board Kconfig selections. Runtime signals are kernel logs for skipped endpoints, failed registrations, bad SSP counts, and topology load failures in later ASoC component binding.
