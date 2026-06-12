# Research: sources/linux/include/linux/tboot.h

## Purpose
Defines the shared kernel/tboot data structures and runtime hooks for Intel Trusted Execution Technology support.

## Important APIs/Data Structures
Shutdown constants encode reboot, S5, S4, S3, halt, and wait-for-SIPI actions. Under `CONFIG_INTEL_TXT`, the header defines packed structures for MAC regions, ACPI generic addresses, ACPI sleep info, and the shared `struct tboot` page. APIs include `tboot_enabled()`, `tboot_probe()`, `tboot_shutdown()`, and `tboot_get_dmar_table()`.

## Control Flow
The kernel probes for a tboot shared structure, exchanges ACPI shutdown and sleep metadata, requests tboot shutdown actions, and may receive a DMAR table adjusted by tboot. Disabled builds return identity/no-op behavior.

## Dependencies
TXT-enabled builds include ACPI table definitions and rely on exact packed layout matching tboot firmware expectations.

## Integration Points
Boot probing, ACPI sleep/shutdown, IOMMU DMAR discovery, and trusted-launch runtime paths use these declarations.

## Risks
Packed layout and UUID values are contract-sensitive. Shutdown enum values must remain ordered from zero to five. Incorrect ACPI sleep data or MAC region alignment can break suspend/resume security flows.

## Test/Build Signals
Build both `CONFIG_INTEL_TXT` and disabled cases. Tests should validate shared-structure UUID/version parsing, shutdown action propagation, DMAR table substitution, and no-op fallback compilation.
