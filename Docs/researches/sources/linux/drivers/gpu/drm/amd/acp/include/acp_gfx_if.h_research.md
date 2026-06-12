# Research: sources/linux/drivers/gpu/drm/amd/acp/include/acp_gfx_if.h

## Purpose

`acp_gfx_if.h` is the ACP-to-AMDGPU interface header. It declares the hardware initialization entry point used by AMDGPU code to validate and initialize ACP support.

## Important APIs/Data Structures

The header declares `amd_acp_hw_init(struct cgs_device *cgs_device, unsigned acp_version_major, unsigned acp_version_minor)`. It includes `cgs_common.h`, which supplies `struct cgs_device`, and `<linux/types.h>`.

## Control Flow

There is no executable control flow. Including code calls the declared function, implemented in `acp_hw.c`, with a CGS device and ACP version numbers.

## Dependencies

The header depends on the AMD CGS common interface and Linux type definitions. It has a conventional include guard `_ACP_GFX_IF_H`.

## Integration Points

This is the direct integration point between AMDGPU code and the ACP hardware helper. The ACP Makefile provides the object that implements the declared symbol.

## Risks

The interface is minimal, so any future ACP initialization requirements would need an ABI/API change here. Include path correctness matters because the header includes `cgs_common.h` by relative include name.

## Test/Build Signals

Build signals include successful compilation of both `acp_hw.c` and any AMDGPU caller including this header. Link signals include resolution of `amd_acp_hw_init()` when ACP files are included in AMDGPU.
