# Research: sources/linux/drivers/gpu/drm/xe/xe_pci.h

## Purpose
`xe_pci.h` declares the minimal PCI driver registration interface and PF lookup helper for the Xe driver.

## Important APIs/Data Structures
- `xe_register_pci_driver()` registers the Xe `pci_driver`.
- `xe_unregister_pci_driver()` unregisters it.
- `xe_pci_to_pf_device()` returns the PF `xe_device` associated with a VF `pci_dev`, or `NULL`.

## Control Flow
The header has no runtime control flow. Module initialization and exit call the registration functions, while SR-IOV-related code can call the PF lookup helper.

## Dependencies
Only `struct pci_dev` is forward-declared. `struct xe_device` is returned by pointer without requiring a full definition in this header.

## Integration Points
- Xe module init/exit code uses the register/unregister functions.
- VF-side or SR-IOV support code can use `xe_pci_to_pf_device()` to reach PF driver data.
- The implementation is in `xe_pci.c`.

## Risks
- The PF lookup helper depends on the implementation's `pci_driver` identity and PF driver data shape; mismatches return `NULL`.
- Callers must tolerate the helper failing when the PF driver is absent or not bound.

## Test/Build Signals
- Link-time coverage verifies that `xe_pci.c` supplies all declarations.
- Module load/unload validates registration paths.
