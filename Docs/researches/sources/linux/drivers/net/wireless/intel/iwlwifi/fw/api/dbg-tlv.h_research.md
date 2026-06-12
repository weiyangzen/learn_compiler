# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/dbg-tlv.h

## Purpose

This header defines the firmware INI debug TLV ABI used to describe debug regions, allocations, triggers, host commands, register/memory configuration sets, time points, dump policies, and dump types.

## Important APIs/data structures

- Common limits and masks include region ID/name/config-name bounds and domain/preset constants.
- `struct iwl_fw_ini_header` prefixes INI debug TLVs with version and domain.
- Region descriptors include device address, address range, FIFOs, error tables, internal buffers, special memory, DRAM allocation ID, and TLV masks in `struct iwl_fw_ini_region_tlv`.
- Allocation, trigger, host-command, and config-set TLVs are represented by `iwl_fw_ini_allocation_tlv`, `iwl_fw_ini_trigger_tlv`, `iwl_fw_ini_hcmd_tlv`, and `iwl_fw_ini_conf_set_tlv`.
- Enums define allocation IDs, buffer locations, region types/subtypes, time points, trigger apply/reset policies, dump policies, and dump type levels.

## Control flow

Firmware debug configuration code parses TLVs from firmware or external configuration, registers regions by ID, allocates requested buffers, applies config sets or host commands at matching time points, and fires triggers to collect selected region masks. Dump completion and split-reset policy are controlled by trigger policy bits.

## Dependencies

The header depends on Linux bit operations and packed endian structures. `debug.h` includes it for runtime debug commands that allocate buffers and report dump completion.

## Integration points

Firmware debug, crash dump, monitor buffer allocation, host-triggered dumps, and time-point-specific debug setup consume these TLVs. It links static firmware TLV metadata to runtime debug collection in the driver.

## Risks

Most structures contain flexible arrays and bit masks that need length validation during parsing. Region IDs and masks must stay within `IWL_FW_INI_MAX_REGION_ID`; invalid dump/reset policies can collect excessive data or reset firmware unexpectedly. Device memory addresses are firmware/platform specific and should not be trusted without type and size checks.

## Test/build signals

Build signals include debug and dump code compiling against the TLV definitions. Runtime signals include parsed INI presets, allocated debug buffers, expected dumps at configured time points, sane region collection sizes, and firmware acknowledgement of dump completion when requested.
