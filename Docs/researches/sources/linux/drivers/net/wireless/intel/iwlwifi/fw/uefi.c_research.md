# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/uefi.c

## Purpose
This file reads iwlwifi platform configuration from UEFI variables. It handles PNVM and reduced-power blobs, CNV common STEP data, SAR/GEO/PPAG/TAS/power/MCC/clock/DSM/PUNCTURING/DSBR/WPFC regulatory data, SGOM/UATS/UNEB AP-type maps, and converts validated UEFI payloads into transport or firmware-runtime state.

## Important APIs/Data Structures
Public APIs include `iwl_uefi_get_pnvm`, `iwl_uefi_get_reduced_power`, `iwl_uefi_reduce_power_parse`, `iwl_uefi_handle_tlv_mem_desc`, `iwl_uefi_get_step_table`, `iwl_uefi_get_sgom_table`, `iwl_uefi_get_uats_table`, `iwl_uefi_get_uneb_table`, `iwl_uefi_get_wrds_table`, `iwl_uefi_get_ewrd_table`, `iwl_uefi_get_wgds_table`, `iwl_uefi_get_ppag_table`, `iwl_uefi_get_tas_table`, `iwl_uefi_get_pwr_limit`, `iwl_uefi_get_mcc`, `iwl_uefi_get_eckv`, `iwl_uefi_get_wbem`, `iwl_uefi_get_dsm`, `iwl_uefi_get_puncturing`, `iwl_uefi_get_dsbr`, and `iwl_uefi_get_phy_filters`.

The key local helper is `iwl_uefi_get_variable`, wrapped by verified-variable helpers that check EFI service availability and minimum size. Data layouts are declared in `fw/uefi.h`; local `struct iwl_uefi_pnvm_mem_desc` describes PNVM DRAM chunks.

## Control Flow
Variable reads use a two-step EFI `get_variable` flow to discover size, allocate memory, then fetch data. PNVM and reduced-power paths read a UEFI package and parse TLVs; reduced-power parsing searches for a matching SKU and collects `IWL_UCODE_TLV_MEM_DESC` chunks into an `iwl_pnvm_image`.

Regulatory readers fetch one UEFI variable, validate revision and exact or minimum size, copy values into `struct iwl_fw_runtime`, and free the variable. WRDS/EWRD populate SAR profiles, WGDS populates GEO profiles, PPAG selects revision-specific subband counts, WTAS copies TAS selection and country block list, DSM loads all supported functions once and caches them, and smaller readers return SPLC, WRDD, ECKV, WBEM, puncturing, DSBR, and WPFC values.

## Dependencies
The file depends on Linux EFI runtime services, iwlwifi transport/debug logging, PNVM structures, firmware TLV definitions, runtime/regulatory structures, and endian/packed layout handling. It uses two EFI GUIDs: WIFI and WIFI/BT.

## Integration Points
PNVM loading code can use the PNVM and reduced-power readers before firmware boot. Runtime regulatory setup calls UEFI readers as a platform source before or alongside ACPI fallback. `iwl_uefi_get_step_table` updates `trans->conf` mailbox step fields, while SGOM/UATS/UNEB and WPFC update command payloads later sent to firmware.

## Risks
UEFI variable layouts are external ABI; revision, size, packed layout, and endianness checks are critical. Some functions return `-EINVAL` for missing variables to permit fallback, while puncturing defaults to disabled. DSM caching sets `dsm_funcs_valid` only after a valid table to allow fallback. Array bounds for profiles, subbands, TAS block lists, and PNVM chunks protect against firmware-table corruption.

## Test/Build Signals
Build with `CONFIG_EFI` and without it through the header stubs. Runtime or mocked EFI tests should cover absent runtime services, short variables, unsupported revisions, valid WRDS/EWRD/WGDS/PPAG revisions, TAS block-list overflow, DSM load/cache/fallback behavior, reduced-power SKU matching, PNVM chunk overflow, and UEFI readers freeing allocated buffers on every exit path.
