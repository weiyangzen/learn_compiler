# Research: sources/linux/arch/alpha/include/asm/agp_backend.h

## Purpose
This header defines Alpha-specific AGP backend metadata and operation hooks used by Alpha chipset support code to manage AGP apertures, binding, and address translation.

## Important APIs/data structures
- `alpha_agp_mode`: union exposing AGP capability/mode bitfields such as `rate`, `fw`, `fourgb`, `enable`, `sba`, and request queue depth `rq`.
- `alpha_agp_info`: central per-platform AGP descriptor containing the PCI hose, aperture bus base/size/sysdata, negotiated capability/mode, a private pointer, and backend ops.
- `struct alpha_agp_ops`: function table for `setup`, `cleanup`, `configure`, `bind`, `unbind`, and `translate`.

## Control flow
The header contains no executable flow, but it establishes the lifecycle contract for Alpha AGP implementations: a platform creates an `alpha_agp_info`, invokes `setup`, configures the aperture/mode, binds and unbinds AGP memory objects, and can translate DMA addresses through the backend.

## Dependencies
- Forward-declared `struct pci_controller` and `struct agp_memory` types supplied by PCI/AGP subsystems.
- `u32`, `dma_addr_t`, and `off_t` base types from wider kernel headers.

## Integration points
- Consumed by Alpha chipset files implementing AGP bridges.
- Bridges Alpha machine-vector or hose-level PCI topology with the generic AGP memory-management layer.

## Risks
- Bitfield layout in `alpha_agp_mode` is architecture/compiler sensitive, so it relies on the kernel’s established ABI assumptions.
- `private` and `sysdata` are untyped escape hatches; misuse can make backend interactions opaque and fragile.

## Test/build signals
- Build validation comes from chipset AGP drivers compiling against this contract.
- Runtime signals would be successful AGP aperture setup, bind/unbind operations, and correct address translation on Alpha AGP-capable systems.
