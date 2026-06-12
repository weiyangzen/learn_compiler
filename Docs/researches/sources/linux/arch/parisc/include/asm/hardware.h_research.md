# Research: sources/linux/arch/parisc/include/asm/hardware.h

## Purpose
Architecture header that defines PARISC CPU/platform hardware IDs and low-level platform description data.

## Important APIs/Data Structures
Named structures: `struct hp_hardware`, `struct parisc_device`, `struct parisc_driver`, `struct io_module`, `struct bc_module`, `struct parisc_device_id`, `struct pci_dev`, `struct hardware_path`. Named enums: `enum cpu_type`. Primary exported declarations: `register_parisc_device`, `register_parisc_driver`, `count_parisc_driver`, `unregister_parisc_driver`, `walk_central_bus`, `print_parisc_devices`, `get_pci_node_path`, `init_parisc_bus`, `device_to_hwpath`, `machine_has_merced_bus`. Important macros/constants: `HWTYPE_ANY_ID`, `HVERSION_ANY_ID`, `HVERSION_REV_ANY_ID`, `SVERSION_ANY_ID`, `HPHW_NPROC`, `HPHW_MEMORY`, `HPHW_B_DMA`, `HPHW_OBSOLETE`, `HPHW_A_DMA`, `HPHW_A_DIRECT`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers.

## Dependencies
Direct include dependencies: `linux/mod_devicetable.h`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
