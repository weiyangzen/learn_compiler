# Research: sources/linux/drivers/gpu/drm/i915/intel_pci_config.h

## Purpose
This header centralizes Intel graphics PCI configuration BAR indices and legacy config register bit definitions used by i915 initialization and platform setup.

## Important APIs/Data Structures
- PCI BAR constants for gen2, gen3, gen4+, and gen12 local memory: `GEN2_GMADR_BAR`, `GEN2_MMADR_BAR`, `GEN3_MMADR_BAR`, `GEN3_GTTADR_BAR`, `GEN4_GTTMMADR_BAR`, `GEN12_LMEM_BAR`, and related I/O bars.
- `intel_mmio_bar(int graphics_ver)` selects the MMIO BAR index for gen2, gen3, or later platforms.
- Config registers and fields include MCHBAR location/enables, `DEVEN`, `HPLLCC`, reset-domain fields in `I915_GDRST`, legacy clock-gating controls, GMBUS, display/render clock configuration, ACPI/SCI registers, and `LBPC`.

## Control Flow
The only executable helper is `intel_mmio_bar()`, a switch that returns the MMIO BAR index based on graphics generation. The remaining content is symbolic constants for PCI config reads and writes.

## Dependencies
- No external includes are required by this header.
- Consumers provide PCI config access and graphics generation values.

## Integration Points
- Early device setup uses BAR constants to map MMIO/GTT and local memory apertures.
- Reset, clock, MCHBAR, and firmware/ACPI interaction code can use the config register fields.
- Comments reference the UAPI BSM definition residing outside this header.

## Risks
- BAR layout differs across old generations, so an incorrect generation value maps the wrong resource.
- Legacy bit fields are sparse and platform-specific; writes must preserve unrelated config bits.
- The helper defaults all unknown newer generations to gen4-style GTTMMADR layout, which must remain valid for supported platforms.

## Test/Build Signals
- Compile-time consumers validate the constants and helper signature.
- Runtime failures would appear as bad MMIO mapping or PCI config behavior rather than local unit tests.
