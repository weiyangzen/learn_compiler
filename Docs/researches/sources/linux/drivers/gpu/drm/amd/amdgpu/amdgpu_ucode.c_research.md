# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.c

## Purpose

`amdgpu_ucode.c` centralizes AMDGPU firmware metadata handling. It prints versioned firmware headers for diagnostics, chooses firmware load paths, maps microcode IDs to names, exposes firmware versions through sysfs, copies firmware payloads into a shared BO for PSP/SMU loading, derives firmware filename prefixes from IP versions, and wraps firmware request/release with AMDGPU validation.

## Important APIs/Data Structures

- `amdgpu_ucode_print_*_hdr()` functions decode common, MC, SMC, GFX, RLC, SDMA, PSP, and GPU-info headers with version-specific fields.
- `amdgpu_ucode_validate()` checks that the firmware blob size matches `common_firmware_header.size_bytes`.
- `amdgpu_ucode_get_load_type()` maps ASIC family and requested module parameter behavior to direct, PSP, SMU, or RLC backdoor auto loading.
- `amdgpu_ucode_name()` maps `enum AMDGPU_UCODE_ID` values to human-readable labels.
- `FW_VERSION_ATTR()` generates sysfs `show_*` callbacks for firmware version fields stored on `adev`.
- `amdgpu_ucode_init_single_fw()` extracts the correct payload slice for each ucode ID and copies it into the aggregate firmware BO.
- `amdgpu_ucode_create_bo()`, `amdgpu_ucode_init_bo()`, and `amdgpu_ucode_free_bo()` manage the aggregate firmware buffer.
- `amdgpu_ucode_ip_version_decode()` chooses legacy or generic firmware filename prefixes.
- `amdgpu_ucode_request()` and `amdgpu_ucode_release()` are the main firmware lifetime helpers.

## Control Flow

Firmware request starts by formatting a name into a fixed 128-byte buffer. Required firmware uses `request_firmware()`, optional firmware uses `firmware_request_nowarn()` and logs an informational miss. Loaded blobs are validated against the embedded size header. Callers release the blob with `amdgpu_ucode_release()` regardless of validation success.

Early IP blocks usually call `amdgpu_ucode_ip_version_decode()` to form names. The function first checks legacy ASIC/IP mappings, then falls back to `<ip>_<major>_<minor>_<rev>` names for GC, SDMA, MP0, MP1, UVD, VPE, and ISP.

When firmware is loaded by PSP or SMU rather than directly by engine code, `amdgpu_ucode_create_bo()` allocates a kernel BO large enough for the accumulated `adev->firmware.fw_size`. `amdgpu_ucode_init_bo()` walks `adev->firmware.ucode[]`, copies each firmware sub-image into the BO at page-aligned offsets, records CPU and MC addresses per ucode, and patches MEC jump tables for non-PSP loading. The extraction switch handles split payloads such as SDMA context/control, MEC code/jump table, RLC restore lists, MES code/data, IMU IRAM/DRAM, RS64 stack data, VPE context/control, and UMSCH MM ucode/data.

Sysfs setup creates a single firmware attribute group on the device kobject. Visibility callbacks hide attributes whose version fields are invalid or not present.

## Dependencies

- Linux firmware loader APIs, sysfs device attributes, module support, and endian conversion helpers.
- `amdgpu.h` for ASIC IDs, IP version helpers, device fields, firmware version storage, PSP/SMU state, and BO helpers.
- `amdgpu_ucode.h` for all versioned firmware header layouts and ucode IDs.
- PSP loading code consumes the populated `adev->firmware.ucode[]` descriptors and aggregate BO addresses.

## Integration Points

- Every AMDGPU IP block that needs binary firmware uses these helpers for naming, request, validation, and header decoding.
- PSP and SMU load flows depend on `adev->firmware.fw_size`, `adev->firmware.ucode[]`, and the firmware BO populated here.
- UMSCH MM contributes `AMDGPU_UCODE_ID_UMSCH_MM_UCODE` and `AMDGPU_UCODE_ID_UMSCH_MM_DATA` entries that are handled by the aggregate-copy switch.
- Sysfs tooling reads the generated firmware version attributes for diagnostics.
- Kicker-firmware detection uses a PCI device/revision allowlist through `amdgpu_is_kicker_fw()`.

## Risks

- Validation only checks total blob size. Payload offsets and sub-image sizes are trusted by the extraction logic, so malformed headers can still cause bad copies if not caught earlier by firmware provenance.
- Header version handling is broad and manual. Adding a new firmware layout requires updates in the header union, print routines, extraction switch, and name mapping.
- `amdgpu_ucode_request()` treats a formatted length equal to the buffer size as overflow, but `vsnprintf()` returns the would-have-written length; callers still need to avoid long generated names.
- Aggregate firmware BO offsets depend on `adev->firmware.fw_size` being accumulated correctly by IP blocks before BO creation.
- Legacy naming logic is large and ASIC-specific; missing mappings can change firmware filenames and break older chips.
- Sysfs visibility depends on version fields being initialized consistently by each IP block.

## Test/Build Signals

- Build signal: all firmware header structs and ucode IDs referenced in switches must remain synchronized with `amdgpu_ucode.h`.
- Firmware-load signal: required firmware failures return `-ENODEV`; optional misses log an informational message and allow caller-specific fallback.
- Runtime signal: PSP/SMU firmware load should see nonzero `mc_addr`, `kaddr`, and `ucode_size` for each populated descriptor.
- Sysfs signal: firmware version files appear only when the backing version value is valid.
- Diagnostic signal: enabling DRM debug should print version-appropriate firmware header fields without unknown-version errors for supported blobs.
