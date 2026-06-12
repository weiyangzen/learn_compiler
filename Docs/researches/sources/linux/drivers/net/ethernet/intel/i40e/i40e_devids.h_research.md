# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_devids.h

## Purpose
`i40e_devids.h` defines PCI device IDs recognized by the i40e driver family and a helper macro for identifying X710-TL devices. It is a compact hardware identification header used by probe and device-specific condition logic elsewhere in the driver.

## Important APIs and Data Structures
- Device ID macros cover X710/XL710, XXV710, QEMU, 10G/20G/25G variants, base-T backplane/copper variants, N3000 variants, and X722 variants.
- `I40E_IS_X710TL_DEVICE(d)` returns true for the 1G, 5G, and 10G base-T backplane/copper X710-TL device IDs.
- There are no structs or functions in this file.

## Control Flow
- This header has no runtime control flow.
- The only conditional expression is the `I40E_IS_X710TL_DEVICE` macro, which expands to a three-way equality check.

## Dependencies
- The file is self-contained aside from its include guard and standard preprocessor behavior.
- Consumers provide the device ID value being compared.

## Integration Points
- Probe tables can use these constants to match supported PCI devices.
- Device-specific feature logic can use `I40E_IS_X710TL_DEVICE` to branch on X710-TL hardware behavior.
- Other i40e modules can use the same constants to avoid open-coded PCI IDs.

## Risks
- Missing or incorrect IDs can prevent device binding or select wrong hardware-specific behavior.
- The macro only recognizes three X710-TL IDs; adding related hardware requires updating the macro if behavior should apply.
- Numeric constants are hardware contracts and should not be changed unless correcting an authoritative ID.

## Test/Build Signals
- Build validation is mainly through compile-time use in PCI ID tables and conditionals.
- Runtime validation comes from probe success on each device variant and correct device-specific behavior for X710-TL matches.
- Static review should compare new hardware support against this list and any probe tables that consume it.
