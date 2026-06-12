# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/regulatory.h

## Purpose

This header declares the MLD regulatory initialization and SAR/PPAG/LARI/TAS configuration entry points.

## Important APIs/Data Structures

- `iwl_mld_get_bios_tables()` loads platform regulatory data into firmware runtime state.
- `iwl_mld_configure_lari()` sends LARI DSM/WBEM configuration.
- `iwl_mld_init_ap_type_tables()` sends MCC allowed AP type mapping.
- `iwl_mld_init_tas()` sends TAS configuration.
- `iwl_mld_init_ppag()`, `iwl_mld_init_sgom()`, and `iwl_mld_init_sar()` initialize PPAG, SGOM, and SAR respectively.
- `iwl_mld_config_sar_profile()` applies explicit SAR chain profiles.

## Control Flow

The header does not implement logic, but it separates table loading from individual firmware initialization steps so startup code can call them in the required order.

## Dependencies

It includes `mld.h` and relies on `struct iwl_mld` plus firmware runtime regulatory fields.

## Integration Points

`regulatory.c` implements the functions. Initialization code outside this subset uses these declarations to set up platform regulatory constraints before normal operation.

## Risks

Calling initializers before `iwl_mld_get_bios_tables()` may send default or empty data. SAR profile configuration accepts profile ids directly, so callers must pass values that are valid for the loaded BIOS tables.

## Test/Build Signals

Compilation catches prototype drift. Runtime signal quality depends on the logs in `regulatory.c` and firmware command success during initialization.
