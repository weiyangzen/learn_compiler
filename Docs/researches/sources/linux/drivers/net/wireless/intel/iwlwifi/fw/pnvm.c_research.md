# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/pnvm.c

## Purpose
`pnvm.c` selects, parses, loads, and activates PNVM and reduced-power data for supported Intel Wi-Fi devices. It can source PNVM data from BIOS/UEFI, external `.pnvm` firmware files, or embedded firmware TLVs.

## Important APIs/data structures
- Exported API: `iwl_pnvm_load()`.
- `struct iwl_pnvm_section` describes PNVM payload chunks with firmware offsets.
- `struct iwl_pnvm_image` is filled with parsed chunks, version, and memory descriptors before transport loading.
- `enum iwl_pnvm_source` selects none, BIOS, external file, or embedded source.
- Notification callback `iwl_pnvm_complete_fn()` accepts `PNVM_INIT_COMPLETE_NTFY`.

## Control flow
`iwl_pnvm_load()` returns immediately if SKU ID is empty. Otherwise it loads PNVM data and reduced-power data to transport, registers a notification wait for `PNVM_INIT_COMPLETE_NTFY`, rings the PNVM doorbell through `UREG_DOORBELL_TO_ISR6`, and waits up to `MVM_UCODE_PNVM_TIMEOUT`.

PNVM source selection uses SKU/vendor and device family. Non-Intel SKU prefers BIOS. Devices before AX210 have no PNVM. Devices after AX210 use embedded PNVM. AX210 with GF RF uses an external `.pnvm` file; other AX210 variants use none. BIOS fallback can retry as Intel SKU if BIOS lacks data.

Parsing scans TLVs for matching SKU IDs, reduced-capability information, matching HW type/RF ID, PNVM version, runtime sections, memory descriptors, and section boundaries. Matching data is passed to `iwl_trans_load_pnvm()` and then activated with `iwl_trans_set_pnvm()`. Reduced-power data is read from UEFI, parsed with UEFI helpers, loaded, and activated similarly.

## Dependencies
- Firmware TLV definitions from `file.h`, image/capability state from `img.h`, and command IDs from regulatory/NVM API headers.
- UEFI helpers for PNVM, reduced-power data, and memory descriptors.
- Firmware file loading through `firmware_request_nowarn()`.
- Notification wait framework from `notif-wait.h`.
- Transport PNVM/reduced-power load and set callbacks.

## Integration points
- `dump.c` uses `iwl_pnvm_get_fs_name()` when reporting missing PNVM.
- Firmware startup paths call `iwl_pnvm_load()` after SKU ID discovery.
- Transport state flags (`pnvm_loaded`, `reduce_power_loaded`, failure flags, `reduced_cap_sku`) prevent repeated failed parsing or duplicate loads.

## Risks
- TLV length and alignment validation is critical; malformed PNVM data returns `-EINVAL` or `-ENOENT`.
- Failure flags suppress future attempts, so transient filesystem/UEFI failures can affect later load behavior within the same transport lifetime.
- Embedded PNVM data is not owned by this file; external/BIOS allocations must be freed only when allocated.
- Source-selection policy is device-family and RF-type sensitive.

## Test/build signals
- Test source selection for non-Intel SKU, pre-AX210, AX210 GF, AX210 non-GF, and post-AX210 devices.
- Test valid PNVM parse, SKU mismatch, HW mismatch, too many chunks, missing chunks, malformed TLV lengths, and reduced-power load failure.
- Runtime success signal is receipt of `PNVM_INIT_COMPLETE_NTFY` before timeout and debug log of loaded PNVM version.
