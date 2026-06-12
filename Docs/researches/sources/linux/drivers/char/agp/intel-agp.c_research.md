# Research: sources/linux/drivers/char/agp/intel-agp.c

## Purpose
`intel-agp.c` is the classic Intel AGP host bridge driver. It selects per-chipset bridge descriptors, programs Intel aperture/GATT control registers, hands GMCH-capable systems off to `intel-gtt.c` when appropriate, and registers the PCI driver that exposes Intel AGP bridges to the generic AGP core.

## Important APIs and Data Structures
- Fetch/configure/cleanup helpers are split by chipset family: `intel_fetch_size()`, `intel_8xx_fetch_size()`, `intel_815_fetch_size()`, `intel_configure()`, `intel_815_configure()`, `intel_820_configure()`, and similar variants.
- TLB flush hooks include `intel_tlbflush()`, `intel_8xx_tlbflush()`, and `intel_820_tlbflush()`.
- Static `struct agp_bridge_driver` instances (`intel_generic_driver`, `intel_815_driver`, `intel_820_driver`, etc.) define bridge behavior and mostly delegate generic memory operations to `generic.c`.
- `intel_agp_chipsets[]` maps host bridge PCI IDs to a driver descriptor and display name.
- `agp_intel_probe()`, `agp_intel_remove()`, and `agp_intel_resume()` implement PCI driver lifecycle.

## Control Flow
- Probe allocates an `agp_bridge_data`, stores the AGP capability offset, and first calls `intel_gmch_probe()`. If GMCH/GTT handling claims the device, probe jumps to `agp_add_bridge()`.
- Non-GMCH systems are matched against `intel_agp_chipsets[]` to select the correct bridge driver and to print a chipset name.
- Probe contains a BIOS workaround: if resource 0 exists conceptually but lacks a start address, it uses `pci_assign_resource()` before `pci_enable_device()` so the GART BAR does not stay at zero.
- Each chipset-specific `configure()` routine writes aperture size, aperture bus address, ATTBASE/GATT pointer, and chipset-specific enable/error-clear bits in different config registers.
- Resume simply reruns `bridge->driver->configure()`, relying on the chosen bridge descriptor to restore hardware state.

## Dependencies
- Depends on the AGP core from `agp.h`/`agp_backend.h`, Intel register constants from `intel-agp.h`, and integrated graphics probing from `<drm/intel/intel-gtt.h>`.
- Uses standard PCI subsystem probing, resource assignment, config-space access, and PM ops.

## Integration Points
- Directly integrates with `intel-gtt.c` through `intel_gmch_probe()` and `intel_gmch_remove()`.
- Delegates almost all aperture memory management to generic helpers from `generic.c`.
- Exposes itself as PCI driver `agpgart-intel` and matches a long list of Intel host bridge IDs.

## Risks
- The code is highly table-driven and hardware-specific; using the wrong driver descriptor can silently misprogram aperture size or control bits.
- Several configure paths write magic constants to AGP control registers and clear error bits opportunistically; these are fragile to documentation gaps.
- The BIOS BAR-assignment workaround is essential for broken firmware and easy to lose in refactors.

## Test/Build Signals
- Build success should at least resolve the `intel_gmch_probe()` interface and Intel register definitions from companion files.
- Runtime success signals include probe identifying the expected chipset, `agp_add_bridge()` succeeding, and resume reconfiguration not failing.
- PM support is minimal and only tests restore-via-configure, not full AGP memory state validation.
