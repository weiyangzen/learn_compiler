# Research: sources/linux/drivers/bus/fsl-mc/fsl-mc-bus.c

## Purpose
Implements the core `fsl-mc` bus type and the root platform driver for NXP/Freescale Management Complex containers. It translates the root MC portal into Linux devices, manages discovery of DPRC-contained objects, wires DMA/MSI behavior for child devices, and exposes bus-level rescan/autorescan controls.

## Important APIs/data structures
- `struct fsl_mc`: root platform-driver private state holding the root DPRC device, address-translation ranges, and optional MC control registers.
- `struct fsl_mc_addr_translation_range`: maps MC bus offsets to system physical addresses for object MMIO regions.
- `const struct bus_type fsl_mc_bus_type`: defines match, uevent, probe/remove/shutdown, DMA setup, and sysfs groups for all MC devices.
- Exported device types such as `fsl_mc_bus_dprc_type`, `fsl_mc_bus_dpni_type`, `fsl_mc_bus_dpmcp_type`: classify MC objects for driver binding.
- `fsl_mc_device_add()` / `fsl_mc_device_remove()`: create and destroy Linux-visible MC devices from firmware object descriptors.
- `__fsl_mc_driver_register()` / `fsl_mc_driver_unregister()`: registration wrappers for MC child drivers.
- `fsl_mc_get_version()`, `fsl_mc_get_root_dprc()`, `fsl_mc_get_endpoint()`, `fsl_mc_is_root_dprc()`: exported helpers used by other MC components and child drivers.

## Control flow
- Boot-time init runs `fsl_mc_bus_driver_init()` via `postcore_initcall()`: register the bus, register the root platform driver, initialize DPRC/allocation support, then register a platform-bus notifier.
- The notifier pauses MC firmware early for matched platform devices by setting `GCR1_P1_STOP|GCR1_P2_STOP`, reducing the chance of firmware/SMMU races before full probe.
- `fsl_mc_bus_probe()` allocates root state, optionally maps MC control registers, configures DMA stream ID on ACPI systems, resumes paused firmware, creates a root `fsl_mc_io`, queries firmware version, loads DT address translation ranges, gets the root container ID/API version, and finally synthesizes a root `dprc` device with `fsl_mc_device_add()`.
- `fsl_mc_device_add()` branches on object type:
  - `dprc` objects allocate a full `struct fsl_mc_bus`, initialize `scan_mutex`, mark the device as `FSL_MC_IS_DPRC`, and fetch the container ICID.
  - Non-DPRC objects inherit ICID/MSI domain from the parent DPRC and get default DMA masks.
  - If a child object advertises MMIO regions, `fsl_mc_device_get_mmio_regions()` queries region metadata from firmware and translates addresses.
  - The device is finalized with `device_add()`, which triggers driver probing through the bus callbacks.
- Bus sysfs `rescan` walks devices and calls `dprc_scan_objects()` on root DPRCs under `scan_mutex`.
- Bus sysfs `autorescan` enables or disables DPRC IRQ-driven scanning through `enable_dprc_irq()` / `disable_dprc_irq()`.
- `fsl_mc_get_endpoint()` asks firmware for peer endpoint information, looks up the peer device, and can force a rescan if firmware knows about an endpoint not yet discovered by Linux.
- Removal tears down the root DPRC, destroys the root MC portal, unregisters the notifier, and pauses firmware again for kexec-like scenarios.

## Dependencies
- Linux driver core: `bus_register()`, `device_add()`, `device_del()`, `driver_register()`, `platform_driver_register()`.
- OF/ACPI for root-device matching and DMA configuration: `of_dma_configure_id()`, `acpi_dma_configure_id()`, OF ranges parsing, ACPI IDs.
- IOMMU/DMA helpers: `iommu_device_use_default_domain()`, `arch_teardown_dma_ops()`, DMA mask fields.
- MC command-layer helpers from sibling files: `fsl_create_mc_io()`, `mc_send_command()` wrappers such as `dprc_get_container_id()`, `dprc_get_obj_region()`, `dprc_get_connection()`.
- DPRC/resource allocator subsystems initialized through `dprc_driver_init()` and `fsl_mc_allocator_driver_init()`.

## Integration points
- Child MC object drivers bind through `fsl_mc_bus_type` and type-specific `struct fsl_mc_device_id` tables.
- `fsl-mc-msi.c` relies on ICID/MSI-domain inheritance established here.
- `fsl-mc-uapi.c` depends on root-DPRC bus objects and their `mc_io` portals.
- Firmware object scanning is delegated to `dprc_scan_objects()`, so this file is the entry point but not the full scanner implementation.
- The platform-bus notifier interacts with system IOMMU bring-up by pausing firmware before normal probing.

## Risks
- Device creation depends on firmware-reported type strings and region metadata; unknown types or bad region translations fail device publication.
- MMIO translation has firmware-version quirks, especially for DPMCP/DPRC base addresses, and includes an ACPI-oriented workaround using `mc_portal_base_phys_addr`.
- Rescan/autorescan depend on serialized scanning; callers that bypass `scan_mutex` would risk duplicate discovery or stale topology.
- DMA setup behavior differs between OF and ACPI paths and can fail late if default IOMMU domains are unavailable.
- Root removal pauses firmware unconditionally when control registers are present; incorrect register discovery could affect shutdown behavior.

## Test/build signals
- Build linkage is signaled by many `EXPORT_SYMBOL_GPL()` exports consumed by the rest of the `fsl-mc` stack.
- Probe-time logs include MC firmware version reporting and error paths for container ID/API version/MMIO translation failures.
- Sysfs-visible signals:
  - per-device `modalias`
  - bus-level `rescan`
  - bus-level `autorescan`
- There are no selftests in this file; practical validation is successful root DPRC enumeration, child device creation, and clean probe/remove under both DT and ACPI boot paths.
