# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/nvm.c

## Purpose
This file loads, writes, parses, and applies MVM NVM data, then manages firmware regulatory country-code updates. It reads NVM sections from firmware, optionally overlays an external NVM file, parses the result into `struct iwl_nvm_data`, uploads cached NVM sections back to the NIC when needed, initializes LAR/MCC regulatory state, and handles CHUB MCC notifications.

## Important APIs/Data Structures
Public entry points are `iwl_nvm_init`, `iwl_mvm_load_nvm_to_nic`, `iwl_mvm_update_mcc`, `iwl_mvm_init_mcc`, and `iwl_mvm_rx_chub_update_mcc`. Internal helpers include `iwl_nvm_write_chunk`, `iwl_nvm_read_chunk`, `iwl_nvm_write_section`, `iwl_nvm_read_section`, and `iwl_parse_nvm_sections`.

The file uses `struct iwl_nvm_access_cmd` and `struct iwl_nvm_access_resp` for NVM firmware access, `mvm->nvm_sections` for section storage, `struct iwl_nvm_data` for parsed configuration, `struct iwl_mcc_update_cmd` plus multiple response versions for regulatory updates, and `struct iwl_mcc_chub_notif` for asynchronous MCC changes. Constants define 2 KiB NVM chunks, read/write opcodes, and firmware status values.

## Control Flow
NVM read starts in `iwl_nvm_init`. It allocates an EEPROM-sized buffer, loops through every possible NVM section, reads chunks until firmware returns less than the chunk size or `-ENODATA`, duplicates each successful section into `mvm->nvm_sections`, wires debugfs blobs when enabled, optionally reads an external NVM file, and parses required sections through `iwl_parse_nvm_sections`.

Chunk reads and writes are firmware host-command exchanges. `iwl_nvm_read_chunk` sends `NVM_ACCESS_CMD`, validates status and returned offset, copies returned bytes into the caller buffer, and treats a nonzero-offset invalid address as normal end-of-section behavior. `iwl_nvm_write_section` uploads section data in 2 KiB chunks through `iwl_nvm_write_chunk`.

Parsing validates mandatory sections based on NVM type, selects the hardware, software, calibration, regulatory, MAC override, and PHY SKU pointers, applies driver-forced antenna masks, and delegates data interpretation to `iwl_parse_nvm_data`.

Regulatory control uses `iwl_mvm_update_mcc` to send `MCC_UPDATE_CMD`, normalize different firmware response versions into a v8-shaped allocation, validate payload length, and fix a zero MCC into the world domain `"00"`. `iwl_mvm_init_mcc` replays or retrieves regulatory state during startup, and `iwl_mvm_rx_chub_update_mcc` processes firmware country-code notifications when LAR is supported and association state permits it.

## Dependencies
The file depends on firmware command transport through `iwl_mvm_send_cmd`, NVM parsing and fixup helpers, transport and hardware configuration fields, firmware capability/version helpers, cfg80211 regulatory APIs, BIOS MCC lookup, ACPI/SAR geographic profile selection, debugfs blobs, and kernel memory allocation.

## Integration Points
`ops.c` startup calls the NVM acquisition and post-NVM registration path that ultimately depends on `iwl_nvm_init` and `iwl_mvm_init_mcc`. `mvm.h` exposes the NVM and MCC functions for other MVM modules. Regulatory code outside this file consumes `iwl_mvm_update_mcc` responses and `mvm->nvm_data`. Debugfs uses the section blobs populated during NVM reads.

## Risks
NVM section handling is sensitive to firmware status semantics and exact section requirements by NVM type. The shared read buffer is reused for all sections, so the returned byte count must be honored when duplicating data. Response payload length validation is essential because MCC responses contain flexible channel arrays. Regulatory updates are skipped while associated for WiFi-sourced CHUB notifications, so incorrect association detection could apply disruptive regdomain changes. Memory allocated for MCC responses is returned to callers and must be freed by them.

## Test/Build Signals
Build signals include successful compilation with external NVM, debugfs, and LAR-capable firmware definitions. Runtime signals include reading non-empty NVM, parsing mandatory sections for legacy, SDP, and EXT NVM types, external NVM overlay success and failure, NVM upload to NIC, MCC update response handling for old and new firmware response versions, BIOS MCC initialization, CHUB MCC notification processing, and cfg80211 regulatory update success.
