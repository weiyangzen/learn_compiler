# Research: sources/linux/drivers/gpu/drm/vmwgfx/device_include/vm_basic_types.h

## Purpose
This header provides VMware-style fixed-width type aliases, physical page number types, byte-size helpers, max-value macros, and MKS guest statistics ABI structures for vmwgfx device headers.

## Important APIs/data structures
- Integer aliases map Linux types to `uint32`, `int32`, `uint64`, `uint16`, `uint8`, and related signed forms.
- `PA`, `PPN`, `PPN32`, and `PPN64` describe physical addresses and page numbers used in SVGA/MOB tables.
- `Bool`, `MAX_UINT*`, `CONST64U()`, `MBYTES_SHIFT`, and `MBYTES_2_BYTES()` provide common ABI helpers.
- MKS stat structures include `MKSGuestStatCounter`, `MKSGuestStatCounterTime`, `MKSGuestStatInfoEntry`, and `MKSGuestStatInstanceDescriptor`.
- MKS size macros define maximum stats, string, info, and descriptor page counts.

## Control flow
There is no runtime control flow. The MKS descriptor layout is populated by instrumentation code and then read by host-side tooling through pinned guest pages.

## Dependencies
The header includes Linux kernel, memory, and architecture page headers for fixed-width types, atomics, `PFN_UP()`, and page constants.

## Integration points
All SVGA and SVGA3D device headers depend on these aliases. The optional `DRM_VMWGFX_MKSSTATS` path uses the MKS stat types to expose guest driver counters to the host.

## Risks
These aliases and structs participate in device ABI, so size and alignment changes are risky. `MKSGuestStatInfoEntry` is explicitly 32-byte aligned and contains pointer-or-integer unions for host interpretation. The header defines `MBYTES_2_BYTES()` but other headers may expect related size macros from elsewhere.

## Test/build signals
Build signals include successful inclusion by every `device_include` header. Runtime signals for stats include valid page-aligned descriptors, correct PPN arrays, and host-side ability to walk counters, info entries, and strings without corrupt lengths.
