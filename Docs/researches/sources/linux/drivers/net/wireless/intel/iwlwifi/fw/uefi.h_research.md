# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/uefi.h

## Purpose
This header defines UEFI variable names, packed UEFI table layouts, revision constants, table-size macros, and UEFI reader prototypes for iwlwifi platform data. It also supplies no-op or error-returning stubs when EFI support is not enabled.

## Important APIs/Data Structures
Important variable names include `IWL_UEFI_OEM_PNVM_NAME`, `IWL_UEFI_REDUCED_POWER_NAME`, `IWL_UEFI_WRDS_NAME`, `IWL_UEFI_EWRD_NAME`, `IWL_UEFI_WGDS_NAME`, `IWL_UEFI_PPAG_NAME`, `IWL_UEFI_WTAS_NAME`, `IWL_UEFI_DSM_NAME`, `IWL_UEFI_WPFC_NAME`, and others. Packed layouts include `struct pnvm_sku_package`, `struct uefi_cnv_var_wrds`, `struct uefi_cnv_var_ewrd`, `struct uefi_cnv_var_wgds`, `struct uefi_cnv_var_ppag`, `struct uefi_cnv_var_wtas`, `struct uefi_cnv_var_general_cfg`, `struct uefi_cnv_wlan_wbem_data`, `struct uefi_cnv_var_puncturing_data`, `struct uefi_cnv_wlan_dsbr_data`, and `struct uefi_cnv_wpfc_data`.

The header declares all UEFI getter APIs implemented in `fw/uefi.c`, including PNVM/reduced-power parsers and regulatory readers. Under the non-EFI branch, most functions return `-EOPNOTSUPP`, `-EINVAL`, `ERR_PTR(-EOPNOTSUPP)`, or default disabled values.

## Control Flow
The header has compile-time control flow through EFI configuration guards. With EFI enabled, callers link to the implementation. Without EFI, callers can still compile and receive consistent failure/default behavior without adding local preprocessor guards.

## Dependencies
It includes `fw/regulatory.h` for shared SAR/GEO/PPAG/TAS/DSM definitions. The prototypes reference `struct iwl_trans`, `struct iwl_fw_runtime`, `struct iwl_pnvm_image`, and firmware regulatory command structures.

## Integration Points
This is the interface between UEFI platform-variable parsing and the rest of the iwlwifi firmware loader/regulatory stack. `fw/uefi.c` owns implementation details; ACPI/BIOS fallback code can call these APIs uniformly regardless of EFI build support.

## Risks
The size macros encode packed UEFI ABI expectations and must stay synchronized with structure definitions and implementation validation. Stub return values influence fallback behavior, so changing them can alter platform source selection. Flexible-array structures require callers to validate variable size before indexing `vals` or `data`.

## Test/Build Signals
Compile both EFI and non-EFI configurations. ABI tests should assert expected sizes for WRDS/EWRD/WGDS/PPAG revisions, validate stub return codes, and cover all callers that include this header without `CONFIG_EFI`.
