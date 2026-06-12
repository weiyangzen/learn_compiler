# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/ih_v7_0.h

## Purpose

This header declares the AMDGPU IH v7.0 IP-block descriptor. It is the public selection hook for the v7 interrupt handler implementation.

## Important APIs/data structures

The single exported symbol is `extern const struct amdgpu_ip_block_version ih_v7_0_ip_block;`, implemented in `ih_v7_0.c`.

## Control flow

The header contains no runtime flow. It enables other AMDGPU code to reference the descriptor, after which normal IP-block lifecycle callbacks drive initialization and teardown.

## Dependencies

Consumers must already have the `struct amdgpu_ip_block_version` type available from common AMDGPU headers. The include guard protects repeated inclusion.

## Integration points

ASIC/IP selection code includes this header to insert `ih_v7_0_ip_block` into a device's IP block list. That connects the v7 IH implementation to early init, software init, hardware init, interrupt pointer handling, and power-management callbacks.

## Risks

The header is minimal; the main risk is selecting this descriptor for incompatible hardware or failing to link the implementation. Version compatibility is enforced by higher-level ASIC tables, not by this file.

## Test/build signals

Compile/link tests should confirm that `ih_v7_0_ip_block` is visible and resolved. Runtime validation is provided by successful IH v7.0/v7.1 device initialization and interrupt handling.
