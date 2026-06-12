# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/alive.h

## Purpose

This header defines firmware ALIVE notification layouts and related initialization, card-state, radio-version, and firmware error-recovery wire contracts.

## Important APIs/data structures

- ALIVE status bits include `ALIVE_RESP_UCODE_OK`, `ALIVE_RESP_RFKILL`, `IWL_ALIVE_STATUS_OK`, and `IWL_ALIVE_STATUS_ERR`.
- Firmware type and subtype enums identify runtime, WoWLAN, reduced, alive-only, AP, WIPAN, and initialize images.
- `struct iwl_lmac_alive`, `struct iwl_umac_alive`, and debug-address structs carry firmware version and SRAM debug pointers.
- `struct iwl_alive_ntf_v3`, `iwl_alive_ntf_v7`, and `iwl_alive_ntf` define versioned ALIVE payloads.
- `struct iwl_init_extended_cfg_cmd`, `struct iwl_radio_version_notif`, card-state flags, and `struct iwl_fw_error_recovery_cmd` cover adjacent init/recovery messages.

## Control flow

Driver firmware-start code waits for an ALIVE notification, selects the versioned structure according to command API capabilities, validates status, records debug/error pointers, and only then continues with queue setup and init commands. Extended init configuration is sent before init completion to tell firmware which early commands to wait for.

## Dependencies

The header depends on kernel fixed-width endian types and bit macros supplied by includers. It is referenced by command ID definitions and firmware runtime/startup code.

## Integration points

Transport and op-mode startup parse these structures after firmware boot. Debug collection uses the LMAC/UMAC error and log table addresses. RF-kill and card-state flags feed device availability and thermal/kill handling.

## Risks

Multiple ALIVE versions differ in LMAC count, IMR data, SKU ID, and platform ID. Using the wrong layout corrupts parsed debug pointers and can break subsequent crash dumps. Status and RF-kill bits must be checked before treating firmware as operational.

## Test/build signals

Build signals are ABI structure compilation and packed layout use. Runtime signals include valid ALIVE status, sane firmware versions, nonzero debug table addresses when supported, and correct startup failure when ALIVE reports invalid firmware.
