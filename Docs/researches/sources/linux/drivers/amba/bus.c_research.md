# Research: sources/linux/drivers/amba/bus.c

## Purpose
This file implements the Linux AMBA bus core. It defines device/driver matching, ID probing, uevents, probe/remove/shutdown paths, DMA and IOMMU configuration, runtime PM clock handling, and helper APIs for allocating, registering, and unregistering AMBA devices and drivers.

## Important APIs/Data Structures
- `const struct bus_type amba_bustype` is the subsystem anchor.
- `amba_lookup()` matches `struct amba_device` against an AMBA ID table, with CoreSight/UCI-aware matching through `amba_cs_uci_id_match()`.
- `amba_read_periphid()` powers the device enough to read peripheral and component IDs from the end of its register space.
- `amba_probe()`, `amba_remove()`, and `amba_shutdown()` are the generic lifecycle wrappers around driver callbacks.
- Exported registration helpers include `__amba_driver_register()`, `amba_driver_unregister()`, `amba_device_alloc()`, `amba_device_add()`, `amba_device_register()`, `amba_device_unregister()`, and region helpers.

## Control Flow
The main match path starts in `amba_match()`. If a device lacks a cached `periphid`, it tries `amba_read_periphid()` first, temporarily attaching to power domains, enabling the APB clock, deasserting resets, ioremapping the resource, and reading PID/CID registers. Successful identification unsuppresses uevents and emits `KOBJ_ADD`.

On probe, the bus core:
1. decodes DT IRQs,
2. applies OF clock defaults,
3. attaches the PM domain,
4. enables the APB clock,
5. initializes runtime PM state,
6. calls the AMBA driver’s `probe()`.

DMA setup happens in `amba_dma_configure()`, which uses either OF or ACPI DMA configuration and then opts into the default IOMMU domain unless the driver manages DMA itself. Runtime PM hooks only gate the peripheral clock because the comment states that doing so does not lose device context.

The file also registers a stub `amba-proxy` driver at late init on modular builds to avoid a chicken-and-egg problem where uevent-driven module loading would otherwise never trigger `amba_match()`.

## Dependencies
- Device model core, PM domain/runtime PM, clocks, resets, IO mapping, OF IRQ/device helpers, ACPI DMA helpers, and IOMMU/DMA ops.
- `struct amba_device` and `struct amba_driver` definitions from `linux/amba/bus.h`.

## Integration Points
- AMBA bus devices and drivers across the tree depend on this file for enumeration and binding.
- Firmware discovery can come from DT or ACPI, and the DMA path supports both.
- User space sees AMBA uevents via `AMBA_ID` and `MODALIAS=amba:d...`.

## Risks
- Peripheral ID reading depends on temporary power/clock/reset sequencing; failures are mapped to `-EPROBE_DEFER` in match context to avoid breaking driver registration.
- The probe path manually mirrors resource/power setup and unwind ordering; partial-failure handling must stay correct.
- Runtime PM assumes pclk gating is context-safe for all AMBA devices using this core.

## Test/Build Signals
- `postcore_initcall(amba_init)` registers the bus early; `late_initcall_sync(amba_stub_drv_init)` adds the proxy driver later on modular systems.
- Validation includes successful AMBA modalias generation, correct ID matching, probe ordering with deferred resources, and DMA/IOMMU setup on both OF and ACPI-described devices.
