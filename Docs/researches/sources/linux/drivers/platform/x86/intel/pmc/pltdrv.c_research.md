# Research: sources/linux/drivers/platform/x86/intel/pmc/pltdrv.c

## Purpose
`pltdrv.c` is a compatibility enumeration helper for Intel PMC Core. It creates an `intel_pmc_core` platform device on older supported CPUs that may lack the preferred ACPI device, allowing the main PMC core platform driver to probe.

## Important APIs/Data Structures
- `intel_pmc_core_platform_ids` is the limited CPU allowlist for synthetic platform-device creation.
- `pmc_core_device` stores the allocated platform device.
- `intel_pmc_core_release()` releases the heap-allocated device object.
- `pmc_core_platform_init()` and `pmc_core_platform_exit()` are module init/exit functions.

## Control Flow
At module init, the file first checks for ACPI device `INT33A1`; if present, it returns `-ENODEV` so ACPI enumeration owns the device. It skips non-dom0 virtualized environments to avoid attaching to unavailable hardware. It then checks the CPU allowlist, allocates a `platform_device`, names it `intel_pmc_core`, assigns a release callback, and registers it. On failure it drops the device with `platform_device_put()`. Module exit unregisters the stored platform device.

## Dependencies
The file depends on ACPI device lookup, platform-device registration, x86 CPU matching, Intel family model constants, CPU feature detection, and Xen dom0 detection.

## Integration Points
The created platform device is consumed by the platform driver in `core.c`, which has `.driver.name = "intel_pmc_core"`. The comment explicitly distinguishes this older enumeration allowlist from the broader CPU support list in `core.c`; new platforms are expected to use ACPI instead.

## Risks
The synthetic device has no hardware resources of its own, so the core driver must discover MMIO through LPIT/default addresses. Expanding this list for new platforms would bypass the intended ACPI enumeration model. The global `pmc_core_device` can be NULL if init returned early, so exit behavior relies on `platform_device_unregister(NULL)` being safe in this context.

## Test/Build Signals
Build signals are compilation as the Intel PMC Core platform helper module. Runtime signals are absence of a synthetic device when ACPI `INT33A1` exists or when running in a guest VM, and successful creation of `intel_pmc_core` only on the listed legacy CPUs.
