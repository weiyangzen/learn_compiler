# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/runtime.h

## Purpose
This header defines `struct iwl_fw_runtime`, the central per-device firmware runtime container used by iwlwifi. It ties together transport state, loaded firmware, paging, shared memory configuration, debug dump scheduling, timestamping, and platform regulatory data.

## Important APIs/Data Structures
Important types are `struct iwl_fw_runtime_ops`, `struct iwl_fwrt_shared_mem_cfg`, `struct iwl_fwrt_dump_data`, `struct iwl_fwrt_wk_data`, `struct iwl_txf_iter_data`, and `struct iwl_fw_runtime`. Runtime fields hold firmware paging blocks, current ucode image, SMEM sizes, dump workers, debug version/error IDs, SAR/GEO/PPAG/SGOM/AP-type/DSM state, and optional debugfs timestamp/TPC state.

Declared APIs include `iwl_fw_runtime_init`, `iwl_fw_runtime_suspend`, `iwl_fw_runtime_resume`, `iwl_init_paging`, `iwl_free_fw_paging`, `iwl_get_shared_mem_conf`, `iwl_set_soc_latency`, and `iwl_configure_rxq`. Inline helpers are `iwl_fw_runtime_free` and `iwl_fw_set_current_image`.

## Control Flow
Callers initialize the runtime with transport, firmware, operation callbacks, sanitizer callbacks, and debugfs directory. During operation, op modes update the current firmware image, initialize paging, request shared memory configuration, trigger debug dumps, and populate platform regulatory state. Freeing cancels dump workers, deletes debug TLV timers, and releases D3 debug memory.

## Dependencies
It includes iwlwifi configuration, transport, firmware image, debug API, paging, power, ACPI, NVM utilities, and regulatory headers. The structure depends on delayed work, firmware dump descriptors, debug TLV triggers, platform BIOS source enums, and firmware command payload structures.

## Integration Points
Firmware runtime sits between transport and op mode code. `fw/smem.c` fills `smem_cfg`; `iwl-dbg-tlv.c` uses the dump worker and debug fields; UEFI/ACPI regulatory readers fill SAR/GEO/PPAG/TAS/DSM members; paging and RX queue configuration code operate through the declared APIs.

## Risks
This is shared state across asynchronous workers, firmware notifications, suspend/resume, and teardown. Free paths must cancel timers/work before memory disappears. The union in `iwl_fwrt_dump_data` depends on `iwl_trans_dbg_ini_valid()` choosing the correct interpretation. Regulatory arrays must stay consistent with limits from `fw/regulatory.h`.

## Test/Build Signals
Compile coverage should include configurations with and without debugfs, ACPI, and EFI. Runtime tests should cover init/free, suspend/resume, paging setup and cleanup, shared-memory parsing, debug dump worker cancellation, and platform table population for maximum SAR/GEO/PPAG sizes.
