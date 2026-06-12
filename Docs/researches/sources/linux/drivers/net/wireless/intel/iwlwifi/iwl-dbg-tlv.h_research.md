# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-dbg-tlv.h

## Purpose
This header exposes the debug TLV management interface and list data structures used by iwlwifi firmware runtime debugging.

## Important APIs/Data Structures
Constants `IWL_DBG_TLV_MAX_PRESET` and `ENABLE_INI` define the module-parameter range for firmware debug INI presets. `struct iwl_dbg_tlv_node` wraps a list node and copied `struct iwl_ucode_tlv`. `union iwl_dbg_tlv_tp_data` currently carries an optional firmware RX packet for time-point matching. `struct iwl_dbg_tlv_time_point_data` owns trigger, active trigger, host-command, and config lists per time point.

APIs declared here are `iwl_dbg_tlv_load_bin`, `iwl_dbg_tlv_free`, `iwl_dbg_tlv_alloc`, `iwl_dbg_tlv_init`, `_iwl_dbg_tlv_time_point`, `iwl_dbg_tlv_init_cfg`, and `iwl_dbg_tlv_del_timers`. Inline wrappers provide asynchronous and synchronous time-point collection variants.

## Control Flow
Callers initialize list state with `iwl_dbg_tlv_init`, feed TLVs with `iwl_dbg_tlv_alloc`, optionally load the external binary, initialize runtime configuration with `iwl_dbg_tlv_init_cfg`, and invoke time points through `iwl_dbg_tlv_time_point` or `iwl_dbg_tlv_time_point_sync`. Cleanup uses `iwl_dbg_tlv_free` and timer deletion.

## Dependencies
The header includes Linux device/types headers, firmware file definitions, and firmware debug TLV API definitions. It forward-declares `struct iwl_trans` and `struct iwl_fw_runtime`.

## Integration Points
The driver loader, transport debug state, and firmware runtime hooks use this header to share debug TLV state. The inline wrappers hide the sync flag while preserving a single implementation in `iwl-dbg-tlv.c`.

## Risks
`struct iwl_dbg_tlv_node` stores a flexible TLV payload immediately after the fixed TLV header allocation in the implementation, so allocation sizes must match TLV length. Time-point data lists must be initialized before allocation and drained before transport teardown. `ENABLE_INI` is part of module parameter semantics and must stay above preset values.

## Test/Build Signals
Compile users with and without firmware debug features. Tests should verify list initialization, inline wrapper behavior, sync flag forwarding through `_iwl_dbg_tlv_time_point`, and cleanup after TLV allocation.
