# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/ih_v6_1.h

## Purpose

This header publishes the IH v6.1 AMDGPU IP-block descriptor. It lets ASIC/IP assembly code reference the v6.1 interrupt handler implementation without exposing its internal helpers.

## Important APIs/data structures

The only declaration is `extern const struct amdgpu_ip_block_version ih_v6_1_ip_block;`. The descriptor provides the lifecycle callback table implemented in `ih_v6_1.c`.

## Control flow

There is no control flow in this file. Runtime behavior begins when the AMDGPU device lifecycle invokes callbacks through the exported descriptor.

## Dependencies

The header depends on consumers having visibility of `struct amdgpu_ip_block_version` from common AMDGPU headers. The include guard prevents multiple declaration.

## Integration points

This file is the integration point between ASIC version selection and the IH v6.1 implementation. Adding the exported descriptor to a device IP block list wires the v6.1 IH callbacks into early init, software init, hardware init, suspend/resume, and power-management paths.

## Risks

The main risk is linkage or configuration mismatch: selecting this descriptor for hardware that expects different OSSSYS registers would route lifecycle calls into the wrong implementation. The header itself has no logic to enforce version compatibility.

## Test/build signals

Build signals are successful compile/link of any code referencing `ih_v6_1_ip_block`. Runtime signals are indirect and come from successful IH v6.1 initialization on the selected ASIC.
