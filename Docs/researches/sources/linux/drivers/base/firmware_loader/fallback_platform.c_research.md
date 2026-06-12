# Research: sources/linux/drivers/base/firmware_loader/fallback_platform.c

## Purpose
This file implements firmware fallback to blobs embedded in platform firmware, specifically via EFI embedded firmware data.

## Important APIs/Data Structures
The only function is `firmware_fallback_platform(struct fw_priv *fw_priv)`. It uses `fw_priv` fields such as `fw_name`, `opt_flags`, `data`, `allocated_size`, and `size`, and finalizes success with `fw_state_done()`.

## Control Flow
The function first requires `FW_OPT_FALLBACK_PLATFORM`. It then asks the LSM for `LOADING_FIRMWARE` permission, queries `efi_get_embedded_fw()` by firmware name, validates that an optional preallocated buffer is large enough, performs `security_kernel_post_load_data()` on the returned blob, allocates a new vmalloc buffer when needed, copies the firmware bytes, stores the size, and marks the request done.

## Dependencies
It depends on EFI embedded firmware support, security hooks, vmalloc, and the internal firmware state machine from `firmware.h`.

## Integration Points
`firmware_loader/main.c` calls this after direct filesystem lookup and optional decompression fail, but before falling back to the sysfs userspace path. It only exists when `CONFIG_EFI_EMBEDDED_FIRMWARE` is enabled.

## Risks
This path assumes the firmware name is stable across platform-firmware metadata and kernel consumers. It also copies the platform blob into request-owned memory, so size mismatches on preallocated buffers cause hard failure instead of partial use. Security hooks can veto access even when the EFI record exists.

## Test/Build Signals
The file is only linked with `CONFIG_EFI_EMBEDDED_FIRMWARE`. Runtime validation comes from successful firmware requests on systems with matching EFI embedded firmware entries and from correct fallback ordering when direct filesystem lookup misses.
