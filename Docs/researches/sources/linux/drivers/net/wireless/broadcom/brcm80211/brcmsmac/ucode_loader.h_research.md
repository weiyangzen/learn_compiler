# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/ucode_loader.h

## Purpose
This header defines the brcmsmac firmware loader contract and the `struct brcms_ucode` container used to hold extracted D11 initialization tables, microcode blobs, sizes, and BOM version fields.

## Important APIs/Data Structures
`struct brcms_ucode` contains LCN and N init table pointers, MIMO and LCN ucode pointers and sizes, and BOM major/minor pointers. Firmware size limits are `MIN_FW_SIZE` and `MAX_FW_SIZE`, and the loader format version is `UCODE_LOADER_API_VER`.

The API includes high-level `brcms_ucode_data_init` and `brcms_ucode_data_free`, plus lower-level `brcms_ucode_init_buf`, `brcms_ucode_init_uint`, `brcms_ucode_free_buf`, and `brcms_check_firmwares`.

## Control Flow
Callers typically check/load firmware through `brcms_ucode_data_init`, use the populated buffers during hardware initialization, and call `brcms_ucode_data_free` during teardown. Lower-level helpers provide indexed extraction and deallocation for the implementation.

## Dependencies
It includes `types.h` for forward declarations, uses `struct brcms_info`, `struct d11init`, little-endian ucode words, and `size_t`.

## Integration Points
The header is included by the loader implementation and by brcmsmac initialization code that needs firmware data. The size limits and API version describe the expected firmware container contract.

## Risks
Firmware pointer ownership is manual and split between buffer pointers and size fields. Callers must not use pointers after `brcms_ucode_data_free`. Firmware size bounds are broad sanity checks, not semantic validation of every table.

## Test/Build Signals
Build firmware-loading code and verify all declarations link. Runtime tests should load valid firmware, reject too-small/too-large or incompatible firmware, and confirm all buffers are freed on both normal detach and partial initialization failure.
