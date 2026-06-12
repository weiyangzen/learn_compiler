# Research: sources/linux/drivers/gpu/drm/xe/xe_uc_fw.c

## Purpose
`xe_uc_fw.c` selects, requests, parses, stores, validates, prints, and uploads GuC/HuC/GSC firmware. It is the central implementation of Xe uC firmware policy: platform-to-blob mapping, module-parameter overrides, SR-IOV VF preload handling, CSS/GSC header parsing, version requirements, BO staging, and DMA transfer to WOPCM.

## Important APIs/Data Structures
Private `struct uc_fw_entry` maps platform/GT type to firmware path and wanted version; `struct fw_blobs_by_type` groups entries by GuC/HuC/GSC. Public functions are `xe_uc_fw_init()`, `xe_uc_fw_copy_rsa()`, `xe_uc_fw_upload()`, `xe_uc_fw_check_version_requirements()`, and `xe_uc_fw_print()`. The implementation fills `struct xe_uc_fw` fields: path, status, wanted/found versions, RSA/uCode sizes, CSS offset, private data size, build type, BO, and GSC-header flag.

## Control Flow
`xe_uc_fw_init()` calls `uc_fw_request()`, which asserts uninitialized state, auto-selects a platform entry, applies SR-IOV VF or module-parameter overrides, marks unsupported/disabled/selected status, requests the firmware, parses headers, prints found release version, and checks version policy except for GSC compatibility version. If a firmware blob was fetched, `uc_fw_copy()` creates a managed BO from the blob, marks it available, and registers cleanup to return status to selected. Upload later requires loadable status, programs GuC DMA source/destination/size registers from the BO GGTT address and CSS offset, waits for DMA completion, disables DMA flags, and marks the firmware transferred or load-failed.

## Dependencies
The file depends on Linux firmware loading, bitfield helpers, DRM managed actions, Xe BO creation/mapping, force-wake and MMIO register access, GuC/GSC/GT/SR-IOV helpers, module parameters, and ABI structures from `xe_uc_fw_abi.h`.

## Integration Points
GuC/HuC/GSC component init paths call `xe_uc_fw_init()` and later use `xe_uc_fw_upload()` or component-specific loaders. SR-IOV VFs use PF-preloaded firmware status. Module parameters can override paths. Debug/diagnostic code calls `xe_uc_fw_print()`, while HuC authentication can call `xe_uc_fw_copy_rsa()` for signature data.

## Risks
Firmware table ordering matters because auto-select iterates from newer to older while checking platform order. Version policy differs by supported vs force-probed platforms and by GSC compatibility version; wrong metadata can reject valid firmware or load incompatible blobs. Header parsing performs many size checks, but incorrect offsets could still affect diagnostics or upload offset. DMA upload requires force-wake held and valid GGTT mapping.

## Test/Build Signals
Build validates firmware table macros, `MODULE_FIRMWARE()` declarations, ABI structure usage, and register names. Runtime signals include successful firmware request logs, parsed version output, correct status transitions, BO creation, DMA completion, and informative missing/error logs pointing to linux-firmware.
