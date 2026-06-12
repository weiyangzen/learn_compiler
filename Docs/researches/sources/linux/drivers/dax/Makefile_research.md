# Research: sources/linux/drivers/dax/Makefile

## Purpose

This Makefile maps DAX Kconfig selections to concrete object files. It is the build-time manifest for the DAX core, device-dax drivers, PMEM integration, CXL integration, fsdev mode, and HMEM support.

## Important APIs/Data Structures

- There are no runtime APIs, but the object groupings are important: `dax-y := super.o bus.o`, `device_dax-y := device.o`, `dax_pmem-y := pmem.o`, `dax_cxl-y := cxl.o`, and `fsdev_dax-y := fsdev.o`.
- Conditional object lines such as `obj-$(CONFIG_DEV_DAX_KMEM) += kmem.o` determine which implementation files participate in the final kernel image.

## Control Flow

The build starts by always descending into `hmem/`, then conditionally adds the DAX core and optional frontends according to the selected `CONFIG_*` symbols. The resulting link composition establishes the runtime layering: core services from `super.o` and `bus.o`, then one or more drivers that bind to dax devices.

## Dependencies

- Consumes the symbols defined in `drivers/dax/Kconfig`.
- Depends on the kbuild object-composition rules for multi-object modules such as `dax.o`.

## Integration Points

- Connects Kconfig to the source files covered elsewhere in this work item.
- The `obj-y += hmem/` line ensures the HMEM subdirectory participates in the build graph independently of the rest of the DAX core object composition.

## Risks

- Incorrect object grouping here can cause missing symbols at link time or can silently omit a driver even when its Kconfig symbol is enabled.
- Because `dax.o` is built from multiple source files, rearranging those core objects has subsystem-wide consequences.

## Test/Build Signals

- Build signal: successful kernel or module linkage for the selected DAX configurations is the primary validation point.
- Runtime signal: the presence or absence of specific DAX frontends should track the Makefile’s `CONFIG_*` conditionals exactly.

