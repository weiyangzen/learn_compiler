# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/dhc.h

## Purpose

This header defines the Debug Host Command (DHC) ABI for table-indexed debug/integration operations, TAS status retrieval, and UMAC TWT operation triggering.

## Important APIs/data structures

- `enum iwl_dhc_table_id` selects integration or tools tables through high bits in `index_and_mask`.
- `enum iwl_dhc_umac_tools_table` includes TAS status retrieval.
- `enum iwl_dhc_umac_integration_table` includes TWT operation and TLC debug configuration entries.
- `struct iwl_dhc_cmd` carries payload length, descriptor/index/mask, and flexible data.
- `struct iwl_dhc_payload_hdr`, TAS status per-radio/response structures, and response structures define returned data.
- `enum iwl_dhc_twt_operation_type` and `struct iwl_dhc_twt_operation` define integration TWT commands.

## Control flow

Callers set the table bits, UMAC/LMAC target bit, set/get bit, and entry index in `index_and_mask`, append operation-specific data, and send `DEBUG_HOST_COMMAND`. Firmware returns a status and, in newer response versions, the descriptor plus data. TAS tools reads parse a versioned payload header and per-radio status; integration writes can trigger TWT negotiation actions.

## Dependencies

The header references TAS enums from `debug.h`, BIOS value structures, WTAS block-list limits, PHY band values, and endian kernel types. Command IDs are defined in `commands.h`.

## Integration points

Diagnostics and integration tests use DHC to query firmware internals or trigger targeted UMAC behavior without adding dedicated command IDs for each operation. TAS status reporting overlaps with debug and ACPI TAS configuration.

## Risks

`index_and_mask` packs several control fields; wrong bit placement can target the wrong table, processor, or operation. Flexible responses must be length-checked before interpreting operation-specific payloads. TWT operation fields mirror protocol-level negotiation parameters and can cause invalid firmware behavior if inconsistent.

## Test/build signals

Build signals include debug-host-command senders compiling against this ABI. Runtime signals include successful DHC status responses, descriptor echo for v2/v3 responses, valid TAS status payloads, and firmware acceptance of controlled TWT integration commands.
