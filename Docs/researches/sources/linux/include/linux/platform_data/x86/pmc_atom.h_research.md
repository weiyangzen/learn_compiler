# Research: sources/linux/include/linux/platform_data/x86/pmc_atom.h

## Purpose
Defines Intel Atom PMC platform data and register maps for power-management and clock drivers.

## Important APIs and Data Structures
- Macros/constants: `PCI_DEVICE_ID_VLV_PMC`, `PCI_DEVICE_ID_CHT_PMC`, `PMC_BASE_ADDR_OFFSET`, `PMC_BASE_ADDR_MASK`, `PMC_MMIO_REG_LEN`, `PMC_REG_BIT_WIDTH`, `PMC_FUNC_DIS`, `PMC_FUNC_DIS_2`, `BIT_FD_GMM`, `BIT_FD_ISH`, `PMC_S0IX_WAKE_EN`, `BIT_LPC_CLOCK_RUN`, `BIT_SHARED_IRQ_GPSC`, `BIT_ORED_DEDICATED_IRQ_GPSS`. These are primarily constant/helper macro, register/resource constant values used by callers and consumers.
- Functions/prototypes: `pmc_atom_read()`.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.

## Dependencies
The header directly includes `<linux/bits.h>`, so users inherit those type definitions and helper macros.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/x86/pmc_atom.h` is included by legacy board files, platform-device setup code, or the matching power management, and x86 platform driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
