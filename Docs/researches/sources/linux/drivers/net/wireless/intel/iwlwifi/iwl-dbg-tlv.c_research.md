# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-dbg-tlv.c

## Purpose
This file implements iwlwifi firmware runtime debug TLV handling. It validates debug TLVs, stores them by type and time point, loads optional external debug configuration, allocates DRAM monitor buffers, applies debug configuration/host commands, arms periodic triggers, and dispatches debug collection at firmware time points.

## Important APIs/Data Structures
Public APIs are `iwl_dbg_tlv_alloc`, `iwl_dbg_tlv_del_timers`, `iwl_dbg_tlv_free`, `iwl_dbg_tlv_load_bin`, `iwl_dbg_tlv_init`, `iwl_dbg_tlv_init_cfg`, and `_iwl_dbg_tlv_time_point`. Local structures include `enum iwl_dbg_tlv_type`, `struct iwl_dbg_tlv_ver_data`, and `struct iwl_dbg_tlv_timer_node`. The implementation stores `struct iwl_dbg_tlv_node` objects in lists declared in `iwl-dbg-tlv.h`.

Key internal paths validate debug-info, buffer-allocation, host-command, region, trigger, and config-set TLVs; allocate coherent DRAM fragments; build `BUFFER_ALLOCATION` commands; update DRAM-info blocks; and merge active triggers according to apply-policy flags.

## Control Flow
TLV ingestion starts at `iwl_dbg_tlv_alloc`: it checks header length, domain enablement, supported TLV type, version range, and invokes a type-specific allocator. `iwl_dbg_tlv_load_bin` optionally reads `iwl-debug-yoyo.bin` and parses TLVs as external config. `iwl_dbg_tlv_init` initializes all lists.

At runtime, `iwl_dbg_tlv_init_cfg` generates active trigger lists and allocates DRAM destinations. `_iwl_dbg_tlv_time_point` handles each firmware time point: early initializes config and DRAM info, after-alive applies buffers and host commands, periodic arms timers, notification-related points match FW packets, and default points run host commands, triggers, and config writes.

## Dependencies
The file depends on firmware debug TLV APIs, `iwl_trans` debug state, `struct iwl_fw_runtime`, DMA coherent allocation, timers, firmware loading, transport command/register/memory accessors, and debug collection through `iwl_fw_dbg_ini_collect`.

## Integration Points
`iwl-drv.c` feeds TLVs from firmware and optional external debug binary. `fw/runtime.h` teardown calls `iwl_dbg_tlv_del_timers`. Firmware runtime time-point hooks call `_iwl_dbg_tlv_time_point` to execute configured debug collection. Transport debug state stores active regions, monitor buffers, domains, restart decisions, and unsupported-region masks.

## Risks
TLVs are untrusted firmware or external binary data, so length, version, domain, ID, and array bounds are critical. Coherent DRAM allocation can partially succeed and must mark unsupported regions. Timer nodes hold TLV pointers, so timers must be shut down before TLVs are freed. Trigger override and `krealloc` list manipulation must preserve list integrity. Some host-command/config writes ignore command failures by design.

## Test/Build Signals
Build with firmware debug and device tracing combinations. Tests should cover valid and corrupt TLVs, domain filtering, external binary load failures, DRAM allocation fallback and cleanup, periodic trigger min interval enforcement, trigger data/config/region override policies, notification packet matching, and teardown with active timers.
