# Research: sources/linux/drivers/pci/hotplug/acpiphp.h

## Purpose
`acpiphp.h` defines the shared data model and function prototypes for the ACPI PCI hotplug driver and its platform-specific extensions.

## Important APIs/Data Structures
`struct slot` wraps the generic `struct hotplug_slot`, links it to an `acpiphp_slot`, and stores the ACPI `_SUN` value. `struct acpiphp_bridge` represents a PCI bus or PCI-to-PCI bridge, its slot list, kref, PCI bus/device references, and removal state. `struct acpiphp_slot` groups all ACPI functions for one physical PCI device number. `struct acpiphp_func` represents an ACPI namespace object/function under a slot. `struct acpiphp_context` embeds `struct acpi_hotplug_context` and the function object. `struct acpiphp_attention_info` lets extension drivers provide attention LED callbacks.

Constants include `ACPI_STA_ALL`, slot flags `SLOT_ENABLED` and `SLOT_IS_GOING_AWAY`, and function flags `FUNC_HAS_STA` and `FUNC_HAS_EJ0`.

## Control Flow
The header itself does not execute logic, but its helper functions convert between generic hotplug slots, ACPI hotplug contexts, functions, ACPI devices, and ACPI handles. The prototypes define the call boundary between `acpiphp_core.c` and `acpiphp_glue.c`.

## Dependencies
The header depends on ACPI, mutex/list users in implementation files, PCI hotplug core types, and PCI bus/device types.

## Integration Points
`acpiphp_core.c` implements hotplug slot registration and attention callback registration. `acpiphp_glue.c` owns bridge/slot discovery and enable/disable logic. `acpiphp_ibm.c` and `acpiphp_ampere_altra.c` register `struct acpiphp_attention_info` providers through the declared APIs.

## Risks
There is a type name collision with CompactPCI's separate `struct slot`; files include only the relevant header to avoid conflict. Lifetime rules for contexts, bridges, and slots are enforced in implementation code, so misuse of embedded container helpers could lead to invalid memory access. Attention callback registration supports only a single provider at a time.

## Test/Build Signals
Build signals include all ACPI hotplug implementation files compiling against the shared structs and prototypes. Runtime signals are indirect: registered hotplug slots should expose `_SUN` names, attention extension callbacks should register successfully, and bridge/slot state flags should drive user-visible status.
