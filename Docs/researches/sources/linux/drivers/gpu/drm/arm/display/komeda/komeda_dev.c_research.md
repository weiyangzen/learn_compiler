# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_dev.c

## Purpose
This file creates and destroys the generic Komeda hardware device abstraction. It maps MMIO, gets clocks/IRQs, identifies chip callbacks, enumerates resources, parses device tree pipeline endpoints, initializes sysfs/debugfs, and handles low-level suspend/resume.

## Important APIs/data structures
Exported APIs are `komeda_dev_create()`, `komeda_dev_destroy()`, `komeda_dev_resume()`, and `komeda_dev_suspend()`. It manages `struct komeda_dev`, sysfs attributes `core_id`, `config_id`, and `aclk_hz`, plus debugfs entries `register` and `err_verbosity`.

## Control flow
Creation obtains the OF match identify function, allocates `komeda_dev`, maps registers, gets and temporarily enables `aclk`, identifies the chip, initializes format tables, enumerates resources, parses DT pipeline nodes and output links, assembles pipelines, records IOMMU presence, disables the clock, and publishes sysfs/debugfs. Destruction removes sysfs/debugfs, re-enables clock for cleanup, destroys pipelines, releases reserved memory, calls chip cleanup, unmaps registers, disables/puts clocks, and frees memory. Resume enables clock/IRQ and optionally connects IOMMU; suspend disconnects IOMMU, disables IRQ, and disables clock.

## Dependencies
It depends on Linux platform, OF graph, reserved memory, PM runtime, DMA mapping, IOMMU, debugfs, seq_file, and DRM print APIs. It calls generic Komeda pipeline assembly and chip callbacks from `komeda_dev_funcs`.

## Integration points
`komeda_drv.c` invokes create/destroy/suspend/resume during platform driver lifecycle. `komeda_kms.c` uses the resulting `komeda_dev` as `drm->dev_private`. D71 supplies the identify and chip callback implementation.

## Risks
The function has several staged cleanup paths; resource lifetime must match devm and manual cleanup. DT parsing requires each enumerated pipeline to have a matching `pipeline` child and `pxclk`. Debugfs register dump calls runtime PM and chip dump callbacks, so missing register bases can break diagnostics.

## Test/build signals
Probe should report a recognized product, create sysfs attributes, expose debugfs entries when enabled, and attach pipelines to output bridge nodes. Suspend/resume should preserve IRQ and IOMMU behavior.
