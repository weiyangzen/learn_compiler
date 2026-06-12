# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/binding.h

## Purpose

This header defines firmware commands for binding MAC contexts to PHY contexts and assigning scheduler time quotas across bindings.

## Important APIs/data structures

- `MAX_MACS_IN_BINDING` and `MAX_BINDINGS` bound firmware binding arrays.
- `struct iwl_binding_cmd_v1` and `struct iwl_binding_cmd` configure binding ID/color, action, member MAC contexts, PHY context, and in v2 the LMAC ID.
- `IWL_BINDING_CMD_SIZE_V1` supports sending the old ABI size.
- `IWL_MVM_MAX_QUOTA` bounds scheduler quota values.
- `struct iwl_time_quota_data_v1`, `struct iwl_time_quota_cmd_v1`, `struct iwl_time_quota_data`, and `struct iwl_time_quota_cmd` define quota allocation, max duration, and v2 low-latency flags.

## Control flow

Callers build a binding command when adding, modifying, or removing a MAC/PHY relationship. Time-quota commands are then sent to describe how firmware should divide scheduler airtime among active bindings. Version checks select v1 or v2 command sizes and decide whether low-latency bits are available.

## Dependencies

The header includes firmware file/image declarations and uses context ID/action values from the broader firmware API. Endian and packed attributes come from kernel headers included by users.

## Integration points

MVM and related op modes use these structures while creating vifs, assigning PHY contexts, enabling multi-context operation, and applying low-latency policy. Command IDs are declared in `commands.h`.

## Risks

Binding IDs, colors, MAC arrays, and PHY IDs must match the currently active firmware context state. A stale color or wrong action can cause firmware to reject the command or bind traffic to the wrong PHY. Quotas must remain within firmware scheduler assumptions and account for non-CDB versus CDB fourth-binding semantics.

## Test/build signals

Build signals are successful compilation of context/binding command senders. Runtime signals include accepted `BINDING_CONTEXT_CMD` and `TIME_QUOTA_CMD` responses, stable multi-vif operation, and no firmware errors after context add/remove cycles.
