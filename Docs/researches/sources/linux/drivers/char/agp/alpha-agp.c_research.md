# Research: sources/linux/drivers/char/agp/alpha-agp.c

## Purpose
This file implements Alpha-platform AGP support using Alpha-specific firmware and hose operations rather than a standard PCI AGP bridge probe. It adapts Alpha AGP hardware into the generic AGPGART bridge model.

## Important APIs/data structures
- `alpha_core_agp_vm_fault()`: VM fault handler translating aperture addresses back to physical pages.
- `alpha_core_agp_driver`: AGP bridge callback table for Alpha.
- `alpha_bridge`: global bridge pointer.
- `alpha_core_agp_setup()`: platform initialization path that queries `alpha_mv.agp_info()`, fabricates a `pci_dev`, and registers the bridge.

## Control flow
- Module init checks `agp_off` and the Alpha machine vector’s `agp_info` hook.
- `alpha_core_agp_setup()` obtains platform AGP info, runs platform setup, constructs a fixed aperture descriptor, allocates a fake `pci_dev`, allocates an AGP bridge, fills callback/state pointers, and registers it with `agp_add_bridge()`.
- Insert/remove memory operations defer to Alpha AGP ops `bind()` and `unbind()`, followed by TLB invalidation through `alpha_mv.mv_pci_tbi()`.
- The VM fault handler translates aperture accesses back to physical pages for user mappings.

## Dependencies
- Alpha architecture support: `asm/machvec.h`, `asm/agp_backend.h`, and Alpha PCI implementation headers.
- Generic AGP backend types and helpers.

## Integration points
- Connects platform-provided Alpha AGP operations to the common AGPGART backend.
- Uses `vm_ops` in the bridge object to provide Alpha-specific page-fault behavior for AGP mappings.

## Risks
- The bridge uses a fabricated `pci_dev`, so lifetime and cleanup expectations differ from ordinary PCI-backed AGP drivers.
- Correctness depends on Alpha machine-vector hooks and platform-specific translation callbacks that are outside this file.
- The cleanup path does not explicitly free the fake `pci_dev`; ownership conventions matter here.

## Test/build signals
- Built with `CONFIG_AGP_ALPHA_CORE`.
- Runtime signals include the `Detected AGP on hose` log and successful `agp_add_bridge()`.
- Practical validation is successful aperture mappings and stable AGP operation on supported Alpha systems.
