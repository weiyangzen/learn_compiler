# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_dc.c

## Purpose
This file builds a paired compression/decompression request-template context in a family-independent way. It fills common request headers and flags, delegates hardware-block construction to the family `dc_ops`, and duplicates the first template into a second slot for decompression.

## Important APIs/Data Structures
The key API is `qat_comp_build_ctx()`. Important data comes from the firmware compression request structures and the family-provided `build_comp_block()` / `build_decomp_block()` callbacks.

## Control Flow
The function zeroes the first template, fills the common compression request framing, calls the family compression-block builder, initializes CRC and request flags, copies the template into a second slot, and then calls the family decompression-block builder for that second half.

## Dependencies
It depends on `adf_accel_devices.h` for the DC callback table and on the firmware compression request definitions.

## Integration Points
It is the generic half of compression context creation used by family-specific compression hardware descriptions, especially the gen6 path in this subset.

## Risks
The main risks are implicit assumptions about the caller-provided buffer size and the fixed common flags baked into the template. Algorithm support differences are delegated to family callbacks and can fail late.

## Test/Build Signals
Signals are explicit errors from family block builders and successful request-template construction. There are no self-tests.
