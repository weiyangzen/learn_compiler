# Research: sources/linux/include/xen/acpi.h

## Purpose
This header defines Xen/ACPI integration hooks for domain-0 and PVH interrupt setup. It lets a Xen initial domain notify the hypervisor about ACPI sleep transitions and translate ACPI/PCI interrupt data into Xen GSI handling.

## Important APIs/Data Structures
`get_gsi_from_sbdf_t` is a callback type for deriving a GSI from segment/bus/device/function encoding. Under `CONFIG_XEN_DOM0`, functions include `xen_acpi_notify_hypervisor_sleep`, `xen_acpi_notify_hypervisor_extended_sleep`, `xen_acpi_suspend_lowlevel`, `xen_acpi_sleep_register`, `xen_pvh_setup_gsi`, `xen_acpi_get_gsi_info`, `xen_acpi_register_get_gsi_func`, and `xen_acpi_get_gsi_from_sbdf`. Without DOM0 support, most functions become no-op or `-1` stubs.

## Control Flow
On Xen initial-domain boot, `xen_acpi_sleep_register` registers Xen-aware ACPI prepare-sleep callbacks and overrides `acpi_suspend_lowlevel` so Xen handles CPU context while ACPI enters S3. GSI helpers are called when PVH or ACPI PCI interrupt setup needs trigger/polarity/GSI data.

## Dependencies
The DOM0 path depends on Xen hypervisor state, `<xen/xen.h>`, ACPI core interfaces, and PCI device definitions. The non-DOM0 path keeps callers buildable without those runtime capabilities.

## Integration Points
It integrates Linux ACPI sleep operations with Xen platform sleep notification, and PCI/ACPI interrupt discovery with Xen PVH/GSI setup.

## Risks
The fallback stubs return `-1`, so callers must treat them as unavailable rather than generic errors. `xen_acpi_sleep_register` only acts for `xen_initial_domain`; registering callbacks in other domains would be wrong. Sleep notification parameter names and ACPI register values must match hypervisor expectations.

## Test/Build Signals
Build signals include compiling both `CONFIG_XEN_DOM0` and non-DOM0 configurations. Runtime signals include successful ACPI S3 path under Xen dom0, hypervisor sleep notifications being accepted, and correct GSI/trigger/polarity extraction for PCI devices.
