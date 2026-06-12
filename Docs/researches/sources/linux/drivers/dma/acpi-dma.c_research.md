# Research: sources/linux/drivers/dma/acpi-dma.c

## Purpose
`acpi-dma.c` provides generic ACPI-side DMA controller registration and DMA channel lookup helpers. It is the ACPI analogue of DT DMA translation glue, allowing consumer devices to resolve `FixedDMA` resources into `dma_chan` objects.

## Important APIs/Data Structures
- Global registry: `acpi_dma_list` protected by `acpi_dma_lock`.
- Registration helpers:
  - `acpi_dma_controller_register()`
  - `acpi_dma_controller_free()`
  - `devm_acpi_dma_controller_register()`
- Consumer helpers:
  - `acpi_dma_request_slave_chan_by_index()`
  - `acpi_dma_request_slave_chan_by_name()`
  - `acpi_dma_simple_xlate()`
- Internal helpers:
  - `acpi_dma_parse_csrt()`
  - `acpi_dma_update_dma_spec()`
  - `acpi_dma_parse_fixed_dma()`

## Control Flow
- A DMA controller driver registers itself with a translation callback and optional filter data.
- Registration optionally parses the ACPI CSRT table to learn request-line ranges and DMA address width.
- A consumer device request walks its ACPI resources, extracts the `FixedDMA` descriptor selected by index or name, then scans the registered controller list.
- For each controller, `acpi_dma_update_dma_spec()` attaches the controller device, optionally rebases `slave_id` relative to CSRT request-line ranges, and invokes the controller’s translation callback.
- If no match is immediately available, the helper returns `-EPROBE_DEFER`.

## Dependencies
- ACPI core, ACPI resource walking, CSRT table access, GSI registration.
- DMAengine API for `dma_request_channel()`.
- Device property API for `"dma-names"` fallback matching.

## Integration Points
- Controller drivers can reuse `acpi_dma_simple_xlate()` by passing a `struct acpi_dma_filter_info`.
- Consumer drivers that want a portable ACPI/DT path can call `acpi_dma_request_slave_chan_by_name()` with `"tx"`/`"rx"` names.

## Risks
- Resource matching against CSRT depends on MMIO base and IRQ equality; firmware inconsistencies can break discovery.
- `acpi_register_gsi()` is used as a workaround for missing MP-table IRQ data, which is pragmatic but platform-sensitive.
- Returning `-EPROBE_DEFER` when no controller can satisfy the request can mask configuration mistakes if callers do not log well.

## Test/Build Signals
- `EXPORT_SYMBOL_GPL()` exposes the registration and lookup helpers to other drivers.
- Runtime success is visible when ACPI-enumerated devices can acquire channels by name or index.
