# Research: sources/linux/drivers/gpu/drm/amd/include/amd_cper.h

## Purpose

This header defines AMDGPU Common Platform Error Record layouts and GUIDs for GPU crashdump, boot, and nonstandard error reporting. It provides packed binary structures that AMDGPU can use to produce or parse CPER records compatible with platform RAS/error-reporting infrastructure.

## Important APIs/Data Structures

- Revision and sizing constants include `CPER_HDR_REV_1`, `CPER_SEC_MINOR_REV_1`, `CPER_SEC_MAJOR_REV_22`, `CPER_MAX_OAM_COUNT`, `CPER_CTX_TYPE_CRASH`, and `CPER_CTX_TYPE_BOOT`.
- GUID macros define notification and section identities such as `CPER_NOTIFY_MCE`, `CPER_NOTIFY_CMC`, `BOOT_TYPE`, `AMD_CRASHDUMP`, `AMD_GPU_NONSTANDARD_ERROR`, and `PROC_ERR_SECTION_TYPE`.
- `enum cper_error_severity` represents nonfatal uncorrected, fatal, corrected, and unused severities.
- `enum cper_aca_reg` names selected ACA register slots and reserves `CPER_ACA_REG_COUNT` as `32` entries.
- Packed CPER structures include `cper_timestamp`, `cper_hdr`, `cper_sec_desc`, nonstandard error header/info/context/body structures, and crashdump fatal/boot bodies.

## Control Flow

- There is no executable control flow; this file defines byte layouts under `#pragma pack(push, 1)`.
- A CPER producer fills `cper_hdr`, appends one or more `cper_sec_desc` records, then writes section payloads such as `cper_sec_nonstd_err`, `cper_sec_crashdump_fatal`, or `cper_sec_crashdump_boot`.
- Validity and flag bitfields indicate which optional header and section fields should be interpreted by consumers.
- Crashdump fatal records carry selected status/address/IPID/syndrome register data, while boot records carry per-OAM boot messages.

## Dependencies

- Includes `<linux/uuid.h>` for `guid_t` and `GUID_INIT`.
- Uses fixed-width integer types and compiler support for packed pragmas and bitfields.
- Integrates with platform CPER/RAS code outside this header that allocates records, fills timestamps/IDs, and publishes data.

## Integration Points

- AMDGPU RAS and crashdump code can use `CPER_CREATOR_ID_AMDGPU` and the AMD section GUIDs to identify GPU-originated CPER entries.
- Machine check and corrected machine check notification GUIDs connect records to platform error-notification categories.
- ACA register dumps integrate hardware error state into the generic CPER container through `cper_sec_nonstd_err_ctx` and crashdump register-data structures.
- Boot diagnostics can report up to `CPER_MAX_OAM_COUNT` OAM messages via the boot crashdump section body.

## Risks

- These are binary ABI structures; compiler packing, bitfield layout assumptions, and field sizes are critical.
- `enum` storage size is compiler-defined in C, so embedding `enum cper_error_severity` in packed on-wire structures depends on the kernel compiler ABI remaining compatible with expected CPER layout.
- GUID or revision mismatches can make records unreadable by firmware or OS error consumers.
- `CPER_ACA_REG_COUNT` leaves sparse named register positions; producers must initialize unused array elements predictably.

## Test/Build Signals

- Build signal: code including this header should resolve `guid_t`, `GUID_INIT`, and fixed-width types.
- Layout signal: any CPER producer should verify serialized record length against `record_length`, section offsets, and section lengths.
- Runtime signal: platform error tools should identify AMDGPU-created records and decode the selected section GUIDs.
- Failure signal: malformed section offsets, wrong revisions, or unexpected record sizes indicate packing or fill-order regressions.
