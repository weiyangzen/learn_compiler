# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/dce_v8_0.h

## Purpose
Declares the public interface for the DCE 8.x AMDGPU display controller implementation. It lets ASIC setup code reference the DCE 8.x IP block descriptors and lets other display paths call the legacy DCE disable helper.

## Important APIs/Data Structures
- `dce_v8_0_ip_block`, `dce_v8_1_ip_block`, `dce_v8_2_ip_block`, `dce_v8_3_ip_block`, and `dce_v8_5_ip_block` are external `struct amdgpu_ip_block_version` descriptors.
- `dce_v8_0_disable_dce(struct amdgpu_device *adev)` is the exported helper for disabling VGA render and active DCE CRTCs.
- The header guard `__DCE_V8_0_H__` prevents duplicate declarations.

## Control Flow
There is no executable control flow in the header. Including code chooses one of the exported IP block descriptors during device setup, or invokes `dce_v8_0_disable_dce()` when it needs to quiesce legacy DCE display hardware.

## Dependencies
- The declarations rely on visible definitions of `struct amdgpu_ip_block_version` and `struct amdgpu_device` from AMDGPU headers included by users of this header.
- The function and object definitions live in `dce_v8_0.c`.

## Integration Points
- ASIC initialization code includes this header to register DCE 8.x IP blocks.
- The virtual KMS path includes this header to call `dce_v8_0_disable_dce()` before using a non-DCE display path.
- Build integration depends on `dce_v8_0.o` being linked whenever these externs are referenced.

## Risks
- Adding declarations here without matching definitions in `dce_v8_0.c` or the AMDGPU build list will cause link failures.
- The header does not include the struct definitions it names, so include order must continue to provide those declarations.
- The single disable helper has broad hardware effects; callers must only use it for ASICs that actually have a DCE engine.

## Test/Build Signals
- Build failures for unknown struct types point to missing include context in consumers.
- Link failures for the IP block symbols or disable helper point to missing `dce_v8_0.o` linkage or mismatched symbol names.
- Runtime signals are indirect: DCE 8.x ASICs should register the expected IP block version and virtual KMS users should not leave legacy CRTCs scanning out.
