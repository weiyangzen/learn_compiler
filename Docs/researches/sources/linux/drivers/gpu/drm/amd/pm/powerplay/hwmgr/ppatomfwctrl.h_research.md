# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ppatomfwctrl.h

## Purpose

`ppatomfwctrl.h` declares the newer Atom firmware control interface used by AMD PowerPlay hardware managers. It defines output structures for voltage, GPIO, SOC15 clock dividers, AVFS, boot values, and SMC DPM board parameters, plus the public helper functions implemented in `ppatomfwctrl.c`.

## Important APIs/Data Structures

- Table-index macros:
  - `GetIndexIntoMasterCmdTable(FieldName)`
  - `GetIndexIntoMasterDataTable(FieldName)`
- Voltage structures:
  - `pp_atomfwctrl_voltage_table_entry`
  - `pp_atomfwctrl_voltage_table`, including GPIO LUT fields plus SVID2/telemetry metadata.
- Hardware metadata structures:
  - `pp_atomfwctrl_gpio_pin_assignment`
  - `pp_atomfwctrl_gpio_parameters`
  - `pp_atomfwctrl_clock_dividers_soc15`
  - `pp_atomfwctrl_avfs_parameters`
  - `pp_atomfwctrl_bios_boot_up_values`
  - `pp_atomfwctrl_smc_dpm_parameters`
- Public helpers retrieve GPU PLL dividers, voltage tables, AVFS information, GPIO information, VBIOS boot values, SMC DPM information, and clock frequency by clock ID.

## Control Flow

The header has no executable flow. It includes `hwmgr.h`, defines firmware master-table index helpers using `offsetof`, declares constants and output structures, and publishes the Atom firmware control function prototypes.

## Dependencies

- Includes `hwmgr.h` for `struct pp_hwmgr`.
- Uses Atom firmware master list structure names in the index macros: `atom_master_list_of_command_functions_v2_1` and `atom_master_list_of_data_tables_v2_1`.
- Typedefs `BIOS_CLKID` from `enum atom_smu9_syspll0_clock_id`.
- Depends on Linux fixed-width integer typedefs from the surrounding kernel include environment.

## Integration Points

Newer AMD PowerPlay/SMU hardware-manager code includes this header when it needs VBIOS/Atom firmware data in driver-native containers. The API separates firmware parsing in `ppatomfwctrl.c` from ASIC policy code that consumes voltage, clock, AVFS, GPIO, and DPM board parameters.

## Risks

- The table-index macros depend on exact firmware master-list struct layouts; firmware header changes can silently change indexes at compile time.
- The structures mix units: clocks are generally 10 kHz, some command outputs are converted from Hz, voltages are mV or firmware-specific coefficient units, and spread-spectrum percentages/frequencies are raw firmware fields.
- `pp_atomfwctrl_smc_dpm_parameters` contains many board wiring and telemetry fields with minimal type-level distinction, making misassignment easy.
- The voltage table has a fixed maximum of 32 entries and no capacity parameter in the API, so implementation-side validation is required.

## Test/Build Signals

- Building `ppatomfwctrl.c` verifies that macros resolve against the Atom firmware headers and all declared structures match implementation usage.
- ABI-style tests should confirm the right helper is used for the target Atom firmware generation rather than legacy `ppatomctrl` helpers.
- Integration tests should validate clock units and voltage units at the call sites that consume these output structures.
- Compile warnings around structure member names are important because most helpers are direct field-copy adapters from firmware tables.
