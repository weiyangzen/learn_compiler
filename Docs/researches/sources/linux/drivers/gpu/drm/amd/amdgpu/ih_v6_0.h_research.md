# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/ih_v6_0.h

## Purpose

This header exposes the IH v6.0 IP-block descriptor to the rest of AMDGPU. It is the public declaration point for code that selects and registers the v6.0 interrupt handler implementation.

## Important APIs/data structures

The only API is `extern const struct amdgpu_ip_block_version ih_v6_0_ip_block;`. The underlying structure is defined in common AMDGPU IP-block headers and implemented in `ih_v6_0.c`.

## Control flow

There is no runtime control flow in the header. Inclusion gives ASIC discovery or IP assembly code access to the v6.0 block descriptor, whose callbacks are invoked later by the AMDGPU device lifecycle.

## Dependencies

The file relies on a prior declaration of `struct amdgpu_ip_block_version` from AMDGPU common headers included by consumers. Its include guard prevents duplicate declaration.

## Integration points

This declaration connects board/IP selection code to `ih_v6_0.c`. Consumers can place `&ih_v6_0_ip_block` in a device IP block list so early init, software init, hardware init, suspend, resume, and power-management hooks are called.

## Risks

The header has little direct risk, but mismatching this declaration with the implementation name would break linkage. Because it does not include the type definition itself, consumers must include appropriate AMDGPU headers before or alongside it.

## Test/build signals

Compile and link coverage should confirm references to `ih_v6_0_ip_block` resolve. Runtime validation is indirect through successful registration and initialization of the IH v6.0 IP block.
