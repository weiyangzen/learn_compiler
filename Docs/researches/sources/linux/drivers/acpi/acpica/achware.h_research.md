# Research: sources/linux/drivers/acpi/acpica/achware.h

## Purpose
`achware.h` defines ACPICA's hardware-facing interface surface. It gathers the prototypes that higher layers use to read and validate ACPI registers, manipulate sleep state, manage GPE hardware state, and, when configured, derive PCI IDs for ACPI regions.

## Important APIs/Data Structures
- Mode control: `acpi_hw_set_mode()` and `acpi_hw_get_mode()`.
- Register access: `acpi_hw_validate_register()`, `acpi_hw_read()`, `acpi_hw_write()`, `acpi_hw_register_read()`, `acpi_hw_register_write()`.
- Sleep handling: legacy and extended sleep/wake helpers such as `acpi_hw_legacy_sleep()` and `acpi_hw_extended_sleep()`.
- GPE hardware helpers: `acpi_hw_gpe_read()`, `acpi_hw_low_set_gpe()`, `acpi_hw_clear_gpe_block()`, `acpi_hw_enable_all_runtime_gpes()`.
- Optional PCI integration: `acpi_hw_derive_pci_id()`.

## Control Flow
Higher-level ACPICA code uses this interface when it transitions from abstract namespace/interpreter logic to concrete register I/O. Event code uses the GPE functions, sleep code uses the legacy or extended paths depending on the platform, and region setup code may ask for PCI identity derivation when PCI support is built in.

## Dependencies
The header depends on `struct acpi_generic_address`, GPE structures, ACPI physical and I/O address types, and compile-time `ACPI_PCI_CONFIGURED` selection. It sits directly above the OSL or architecture-specific register-access implementation.

## Integration Points
It integrates with the hardware (`hw*.o`) and event (`ev*.o`) ACPICA modules, plus any interpreter path that needs to touch real ACPI registers or sleep state.

## Risks
The risks are inherently platform-facing: invalid GAS descriptors, incorrect access widths, reduced-hardware mismatches, and sleep-path differences between legacy and extended FADT styles. Errors here are often catastrophic because they affect power management and interrupt/event delivery.

## Test/Build Signals
Build signals come from the `hw*.o` object set and the `CONFIG_PCI`-gated `hwpci.o` inclusion in the Makefile. Runtime testing must be platform-backed and usually centers on suspend/resume, GPE behavior, and register access sanity.
