# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/ucode_loader.c

## Purpose
This file sequences brcmsmac firmware and initialization-data extraction into a `struct brcms_ucode`. It verifies firmware availability, loads named buffers and size values by index, and frees loaded firmware data on teardown.

## Important APIs/Data Structures
The public functions are `brcms_ucode_data_init` and `brcms_ucode_data_free`. A local enum defines indexes for LCN init tables, N init tables, MIMO and LCN ucode blobs, blob sizes, and BOM version fields.

`struct brcms_ucode` is defined in `ucode_loader.h` and contains pointers for each loaded data object plus size fields for the main ucode blobs.

## Control Flow
Initialization first calls `brcms_check_firmwares`. It then performs a linear chain of `brcms_ucode_init_buf` and `brcms_ucode_init_uint` calls, carrying forward the first negative error and skipping later loads after failure. Freeing unconditionally calls `brcms_ucode_free_buf` on each pointer field that was allocated as a buffer; size fields are not freed.

## Dependencies
The file includes shared definitions from `defs.h`, `types.h`, and `ucode_loader.h`. Actual firmware access is delegated to `brcms_check_firmwares`, `brcms_ucode_init_buf`, `brcms_ucode_init_uint`, and `brcms_ucode_free_buf`, which are declared in the header and implemented elsewhere.

## Integration Points
brcmsmac attach or hardware initialization code calls this loader to populate init tables and microcode pointers before programming D11 cores. Cleanup paths call the free function when driver initialization fails or the device detaches.

## Risks
On a mid-sequence initialization failure, already loaded buffers remain in `ucode` and must be freed by the caller to avoid leaks. The function does not zero the structure before use, so callers should initialize it. Enum indexes are an implicit ABI with the firmware container parser; reordering them breaks extraction.

## Test/Build Signals
Build brcmsmac with firmware loader support. Tests should cover all firmware blobs present, missing firmware, corrupt/short firmware, failure at each staged load with cleanup, and valid sizes for MIMO and LCN ucode blobs.
