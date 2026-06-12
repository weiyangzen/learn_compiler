# Research: sources/linux/drivers/pnp/pnpacpi/rsparser.c

## Purpose
This file converts ACPI resource descriptors to PNP resource/options and encodes selected PNP resources back into ACPI `_SRS` buffers. It supports allocated resources from `_CRS`, possible resource settings from `_PRS`, and resource templates for writes.

## Important APIs/data structures
- `decode_irq_flags()` converts Linux IRQ resource flags into ACPI triggering/polarity/shareability fields.
- `dma_flags()` converts ACPI DMA properties to Linux resource flags.
- `pnpacpi_allocated_resource()` is the `_CRS` walk callback.
- `pnpacpi_option_resource()` is the `_PRS` walk callback.
- `struct acpipnp_parse_option_s` carries the current PNP device and dependent-set flags while parsing options.
- Public local APIs are `pnpacpi_parse_allocated_resource()`, `pnpacpi_parse_resource_option_data()`, `pnpacpi_build_resource_template()`, and `pnpacpi_encode_resources()`.

## Control flow
Allocated-resource parsing clears current resources, walks `_CRS`, adds address-space windows, IRQs including GPIO interrupt resources, memory, I/O, DMA, and selected vendor resources. Option parsing walks `_PRS`, creates dependent sets on start-dependent descriptors, and registers possible IRQ/DMA/port/memory options. Setting resources first counts supported `_CRS` descriptors, builds a same-shape ACPI resource template plus end tag, then `pnpacpi_encode_resources()` fills descriptors sequentially from the PNP resource list by type.

## Dependencies
The file depends on ACPI resource helper APIs, PCI IRQ/resource helpers, PNP resource registration helpers, and the private PNP ACPI header. It has special handling for HP CCSR vendor resources and ACPI GPIO interrupt resources.

## Integration points
`pnpacpi/core.c` calls these functions for protocol `get`, device creation, and protocol `set`. The common PNP manager consumes options produced from `_PRS` and resources produced from `_CRS`.

## Risks
Encoding can only handle a subset of descriptor types; unsupported address/vendor/dependent descriptors in the write template cause `-EINVAL`. Multiple interrupts in one `_CRS` descriptor disable PNP write capability because the encoder emits one interrupt per descriptor. IRQ options above `PNP_IRQ_NR` are ignored. Resource ordering by type counters must match the original `_CRS` template shape for writes to be meaningful.

## Test/build signals
Runtime signals include successful `_CRS` and `_PRS` walks, correct sysfs resource/options output, and successful `_SRS` updates for devices with supported resource templates. Warnings about unknown resource types, multiple interrupts, or invalid IRQ/DMA flags identify parser/firmware compatibility issues.
