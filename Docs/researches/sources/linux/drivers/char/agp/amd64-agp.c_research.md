# Research: sources/linux/drivers/char/agp/amd64-agp.c

## Purpose
This file implements the AGP GART driver for AMD64 on-CPU northbridges together with companion external AGP bridges such as AMD 8151, ULi, VIA, NVIDIA nForce3, and SiS variants. It coordinates aperture validation across northbridges, configures GART translation, and handles chipset quirks.

## Important APIs/data structures
- Core callbacks:
  - `amd64_fetch_size()`
  - `amd_8151_configure()`
  - `amd64_cleanup()`
  - `amd64_tlbflush()`
  - `amd64_insert_memory()`
- Aperture/northbridge helpers:
  - `agp_aperture_valid()`
  - `fix_northbridge()`
  - `cache_nbs()`
- Bridge-specific helpers:
  - `amd8151_init()`
  - `uli_agp_init()`
  - `nforce3_agp_init()`
- PCI driver lifecycle:
  - `agp_amd64_probe()`
  - `agp_amd64_remove()`
  - `agp_amd64_resume()`
  - `agp_amd64_init()`

## Control flow
- Probe enforces a single-bridge policy with `agp_bridges_found`, verifies AGP capability, allocates a bridge, applies AMD 8151 revision quirks if needed, reads AGP mode, validates or repairs northbridge aperture state across all AMD NBs, performs vendor-specific shadow-register setup for NVIDIA or ULi bridges, and registers the bridge.
- Backend init later uses the shared callback table to allocate generic GATT state and configure GART translation in every AMD northbridge.
- Insert-memory writes AMD64 GATT PTEs with architecture-specific bit packing and flushes all GARTs.
- Init can optionally scan unsupported AGP bridges when `agp_try_unsupported` or boot-time `agp=try_unsupported` is enabled.
- Remove releases the bridge and decrements the singleton count; cleanup also releases the aperture resource reservation.

## Dependencies
- AMD northbridge helpers from `asm/amd/nb.h` and `asm/gart.h`.
- E820/aperture validation helpers.
- Generic AGP backend interfaces and PCI config access.

## Integration points
- Bridges generic AGPGART code with CPU-integrated northbridge GART control.
- Cooperates with IOMMU/aperture setup, especially in non-module early-init cases.
- Uses runtime-added PCI dynamic IDs to attempt support for otherwise unlisted AGP bridges when explicitly requested.

## Risks
- This code repairs BIOS aperture setup late in boot; failure to find or reserve a valid aperture aborts the driver to avoid crashes.
- It mixes CPU northbridge programming with external bridge shadow-register setup, which makes the probe path complex and platform-sensitive.
- The singleton `agp_bridges_found` rule prevents multiple concurrent AGP bridges even if unusual hardware topologies existed.

## Test/build signals
- Built with `CONFIG_AGP_AMD64` and `AMD_NB`.
- Runtime logs around unsupported-bridge fallback, aperture repair, and vendor-specific setup are key diagnostics.
- Practical validation is successful bridge registration, valid aperture reservation, working suspend/resume, and stable graphics on AMD64 AGP systems.
