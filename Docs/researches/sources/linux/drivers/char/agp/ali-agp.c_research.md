# Research: sources/linux/drivers/char/agp/ali-agp.c

## Purpose
This file implements AGP bridge support for ALi host chipsets. It provides chipset-specific aperture-size detection, GATT programming, TLB/cache maintenance, PCI probing, and cleanup on top of the generic AGPGART backend.

## Important APIs/data structures
- Register definitions such as `ALI_ATTBASE`, `ALI_TLBCTRL`, `ALI_TAGCTRL`, and `ALI_CACHE_FLUSH_CTRL`.
- Chipset callbacks:
  - `ali_fetch_size()`
  - `ali_configure()`
  - `ali_cleanup()`
  - `ali_tlbflush()`
  - `m1541_cache_flush()`
  - `m1541_alloc_page()`
  - `ali_destroy_page()` / `m1541_destroy_page()`
- Bridge-driver tables:
  - `ali_generic_bridge`
  - `ali_m1541_bridge`
- PCI driver lifecycle:
  - `agp_ali_probe()`
  - `agp_ali_remove()`

## Control flow
- PCI probe checks for the AGP capability, identifies supported ALi device IDs, allocates a bridge, selects either the generic or M1541-specific bridge driver, reads AGP mode, and registers with `agp_add_bridge()`.
- Backend initialization later calls `ali_fetch_size()`, generic GATT allocation, and `ali_configure()` to program aperture size, GATT address, and TLB state.
- Memory allocation and cache flush behavior is specialized for M1541 via custom page alloc/free and cache-flush hooks.
- Remove calls `agp_remove_bridge()` and `agp_put_bridge()`.

## Dependencies
- Generic AGP backend routines from `agp.h` and `<linux/agp_backend.h>`.
- PCI configuration space access.

## Integration points
- Registers as PCI driver `agpgart-ali`.
- Relies on `backend.c` to allocate the scratch page, key list, and generic GATT tables around the chipset-specific callbacks.

## Risks
- Correctness depends on programming chipset-specific config-space registers with legacy encodings; mistakes affect aperture mapping directly.
- The hidden-device-ID logic for ALi M1621-derived variants is vendor-specific and easy to regress.
- Cache/TLB handling differs by chipset revision, especially M1541, so untested changes can create hard-to-debug graphics corruption.

## Test/build signals
- Built with `CONFIG_AGP_ALI`.
- Runtime signals include probe logs naming the detected ALi chipset and successful `agp_add_bridge()`.
- No dedicated tests exist; validation is bridge detection plus stable AGP memory mapping on supported ALi hardware.
