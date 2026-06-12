# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/rfi.c

## Purpose
This file contains Radio Frequency Interference mitigation command support for MVM. It defines a default DDR-frequency-to-WiFi-channel lookup table, provides support detection, sends RFI configuration to firmware, fetches firmware frequency tables, and logs firmware deactivation notifications.

## Important APIs/Data Structures
Public entry points are `iwl_rfi_supported`, `iwl_rfi_send_config_cmd`, `iwl_rfi_get_freq_table`, and `iwl_rfi_deactivate_notif_handler`. The static `iwl_rfi_table` is an array of `struct iwl_rfi_lut_entry` with `IWL_RFI_LUT_SIZE` entries. Firmware commands use `struct iwl_rfi_config_cmd`, `struct iwl_rfi_freq_table_resp_cmd`, and `struct iwl_rfi_deactivate_notif`.

The default table maps adjusted DDR frequencies, expressed in 16.666 MHz units, to affected 5 GHz and 6 GHz channel lists and PHY bands.

## Control Flow
`iwl_rfi_supported` currently returns false unconditionally because platform support detection is not implemented and the feature depends on a platform bugfix. As a result, both configuration and table-fetch APIs normally return `-EOPNOTSUPP`.

If support is enabled in the future, `iwl_rfi_send_config_cmd` must be called with `mvm->mutex` held. It copies either the built-in table or a caller-provided table into `struct iwl_rfi_config_cmd`, marks `cmd.oem` for non-default tables, and sends `RFI_CONFIG_CMD` in the system group. `iwl_rfi_get_freq_table` locks `mvm->mutex`, sends `RFI_GET_FREQ_TABLE_CMD` with response requested, validates exact payload length, duplicates the response, frees the firmware response packet, and returns either the allocated table response or an ERR_PTR.

The notification handler decodes `struct iwl_rfi_deactivate_notif` from the RX buffer and logs the deactivation reason.

## Dependencies
The file depends on `mvm.h`, firmware command ID definitions, PHY band definitions, host command sending, response-packet helpers, kernel allocation, ERR_PTR conventions, and MVM locking.

## Integration Points
`mvm.h` declares the RFI APIs. `ops.c` registers `iwl_rfi_deactivate_notif_handler` in the RX handler table for `RFI_DEACTIVATE_NOTIF`. Platform/OEM code could pass a custom RFI table into `iwl_rfi_send_config_cmd` if support detection is later implemented.

## Risks
The feature is compiled but disabled, so callers must handle `-EOPNOTSUPP`. If support is later enabled, `struct iwl_rfi_config_cmd cmd` should be fully initialized before optional fields such as `oem` are set; as written, only the copied table and possibly `oem` are explicitly written. The table copy assumes caller-provided data has exactly the firmware table shape. Response size validation is strict, so firmware version changes require API updates.

## Test/Build Signals
Build signals are successful compilation of the system-group RFI command IDs and table structures. Runtime tests should first verify unsupported behavior, then with support enabled or mocked verify default-table upload, OEM-table upload, mutex-held expectations, firmware error propagation, frequency-table response duplication, invalid response-size handling, allocation failure behavior, and notification logging.
