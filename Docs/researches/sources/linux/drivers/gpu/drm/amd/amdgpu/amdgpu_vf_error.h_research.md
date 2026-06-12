# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vf_error.h

## Purpose
`amdgpu_vf_error.h` defines SR-IOV VF error categories/subcodes and declares the APIs used to buffer and transmit VF errors to the host/PF side.

## Important APIs/Data Structures
- `AMDGIM_ERROR_CODE_FLAGS_TO_MAILBOX(c, f)` packs a 16-bit error code and 16-bit flags into one mailbox word.
- `AMDGIM_ERROR_CODE(t, c)` builds an error code from a category and 12-bit subcode.
- `enum AMDGIM_ERROR_VF` lists VF-side error subcodes for BIOS/init/fence/IB/resume/reset/test failures.
- `enum AMDGIM_ERROR_CATEGORY` mirrors GIM categories and includes VF, PF, VBIOS, monitor, and GIM categories.
- Public APIs are `amdgpu_vf_error_put` and `amdgpu_vf_error_trans_all`.

## Control Flow
Callers record an error with a VF subcode, flags, and 64-bit payload. The implementation later drains all buffered errors into mailbox messages. The header is intentionally small so callers do not need to know the circular-buffer storage details.

## Dependencies
It depends on AMDGPU device declarations from surrounding includes and on matching host/GIM enum values. The comment explicitly requires the VF enum to stay aligned with the AMD GIM driver.

## Integration Points
The header is consumed by VF error implementation and any SR-IOV VF path that reports initialization, reset, firmware, or test failures. It integrates indirectly with `amdgpu_virt.h` via `adev->virt.vf_errors`.

## Risks
Enum drift from the GIM driver would make host-side error interpretation wrong. Packing macros mask fields to 16 or 12 bits, so out-of-range category or subcode values can be truncated. Callers need to use VF subcodes consistently.

## Test/Build Signals
Compile signals cover declarations and enum names. Runtime validation should inject a test error and confirm the host receives the expected packed category/subcode, flags, and low/high data words.
