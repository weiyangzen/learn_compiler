# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/tonga_ih.h

## Purpose
`tonga_ih.h` exposes the Tonga/VI interrupt handler IP block to AMDGPU device setup code.

## Important APIs/Data Structures
It declares `extern const struct amdgpu_ip_block_version tonga_ih_ip_block`.

## Control Flow
The header contains no runtime control flow. The declared IP block is consumed by code that assembles the device's IP-block list, after which the AMDGPU IP framework invokes the lifecycle callbacks defined in `tonga_ih.c`.

## Dependencies
The declaration requires `struct amdgpu_ip_block_version` to be visible from including code. The implementation depends on AMDGPU IRQ/IH infrastructure and VI register headers.

## Integration Points
This header is the public registration point for the Tonga IH implementation. It connects ASIC setup code to the interrupt ring initialization, decode, pointer, and reset logic.

## Risks
There is only one exported symbol, so the main risk is using the block on non-matching hardware or failing to include it in the IP-block list for hardware that requires the Tonga IH path.

## Test/Build Signals
Build validation is link-time resolution of `tonga_ih_ip_block`. Runtime validation is successful IH IP-block initialization and interrupt delivery on supported VI hardware.
