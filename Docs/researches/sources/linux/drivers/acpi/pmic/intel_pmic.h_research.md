# Research: sources/linux/drivers/acpi/pmic/intel_pmic.h

## Purpose
Defines the shared contract between the Intel PMIC opregion framework and PMIC-specific variant drivers.

## Important APIs/Data Structures
`struct pmic_table` maps AML opregion addresses to PMIC register numbers and optional control bits. `struct intel_pmic_opregion_data` is the central vtable containing power/thermal/policy/raw-temperature hooks, optional MIPI-sequence and LPAT conversion helpers, and pointers to power/thermal address tables. The file declares `intel_pmic_install_opregion_handler()`.

## Control Flow
There is no direct runtime logic here, but all Intel PMIC variant drivers populate one static `intel_pmic_opregion_data` instance and pass it into the shared installer. The function-pointer layout determines which opregion features are actually supported at runtime.

## Dependencies
Depends on LPAT conversion types and regmap-facing callback signatures. It is consumed by the shared framework and every Intel-family PMIC opregion implementation in this directory.

## Integration Points
This header is the stable internal interface for the ACPI PMIC subtree. The shared framework interprets table counts and NULL function pointers to decide which address spaces and operations are available.

## Risks
Because most feature presence is encoded by NULL/non-NULL callbacks and table counts, mistakes in static initializers can silently drop functionality or expose partially implemented opregions.

## Test/Build Signals
Build signal is successful compilation/linking across the shared core and all variant sources. Runtime behavior reflects whether the populated callback table matches AML expectations for the target PMIC.
