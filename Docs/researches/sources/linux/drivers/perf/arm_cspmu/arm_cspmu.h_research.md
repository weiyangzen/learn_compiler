# Research: sources/linux/drivers/perf/arm_cspmu/arm_cspmu.h

## Purpose
`arm_cspmu.h` defines the shared ABI between the generic Arm CoreSight Architecture PMU driver and vendor backends. It centralizes register offsets, bit fields, sysfs helper macros, PMIIDR implementer IDs, core data structures, and exported registration APIs.

## Important APIs/Data Structures
The header defines event and format attribute macros such as `ARM_CSPMU_EVENT_ATTR`, `ARM_CSPMU_FORMAT_EVENT_ATTR`, `ARM_CSPMU_FORMAT_FILTER_ATTR`, and `ARM_CSPMU_FORMAT_FILTER2_ATTR`. Register definitions cover counter registers, event type registers, filters, interrupt enables, overflow status, PMCFGR, PMCR, PMIIDR, and PMPIDR fields.

`struct arm_cspmu_hw_events` holds active event pointers and a used-counter bitmap. `struct arm_cspmu_impl_ops` is the vendor callback table for event/format attributes, identifier/name strings, cycle-event detection, event type decoding, cycle and event filters, event validation, filter reset, and event visibility. `struct arm_cspmu_impl_match` describes backend module matching by PMIIDR value/mask and init callback. `struct arm_cspmu` is the full generic PMU descriptor shared with backends.

## Control Flow
Backends include this header, define attribute arrays and callback implementations, and register an `arm_cspmu_impl_match` with the generic driver. The generic driver fills default ops and then lets a backend replace selected callbacks during probe. Event operations later call through `cspmu->impl.ops` for backend-specific behavior.

## Dependencies
The header depends on Linux ACPI, bitfield, cpumask, device, module, perf, platform-device, and type definitions. The optional `arm_cspmu_acpi_dev_get()` declaration is available only for `CONFIG_ACPI && CONFIG_ARM64`; otherwise a stub returns NULL.

## Integration Points
This file is included by `arm_cspmu.c`, `nvidia_cspmu.c`, and `ampere_cspmu.c`. It is also the contract for any future backend module: the backend must provide a PMIIDR match and may override only the operations it needs while relying on generic counter management.

## Risks
Backends directly access `struct arm_cspmu` fields such as `base0`, `base1`, and `impl.ctx`, so layout changes affect all vendors. Event mask defaults are broad 64-bit masks, but default format strings expose only lower config ranges; vendor backends must override formats when using different encodings. Implementer-only PMIIDR matching can be too coarse for vendors with multiple product families unless backend code adds product-level dispatch.

## Test/Build Signals
Build signals include all users compiling against the same structure definitions and exported function prototypes. Runtime signals include vendor callbacks successfully replacing generic ops, sysfs event formatting through `arm_cspmu_sysfs_event_show()`, and ACPI-associated-device lookup working for backends that need device properties.
