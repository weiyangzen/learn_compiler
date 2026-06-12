# Research: sources/linux/drivers/dma/dw/acpi.c

## Purpose
- Provides ACPI DMA translation support for DesignWare DMAC instances by registering the controller with the ACPI DMA helper layer.
- Converts ACPI `slave_id` information into the `dw_dma_slave` filter parameters expected by the shared DW DMAC core.

## Important APIs/Data Structures
- `dw_dma_acpi_filter()` adapts `struct acpi_dma_spec` into a temporary `struct dw_dma_slave` and then delegates channel selection to `dw_dma_filter()`.
- `dw_dma_acpi_controller_register()` allocates `struct acpi_dma_filter_info`, populates its capability mask and filter function, and registers the controller.
- `dw_dma_acpi_controller_free()` unregisters the ACPI DMA controller mapping.

## Control Flow
- Transport drivers call `dw_dma_acpi_controller_register()` after successful probe; it returns immediately if the device has no ACPI companion.
- ACPI client lookups later invoke `dw_dma_acpi_filter()`, which reconstructs source/destination request IDs plus master selections from driver data and asks the common core to choose a matching channel.
- Removal paths call `dw_dma_acpi_controller_free()` to unregister the mapping.

## Dependencies
- Depends on ACPI core APIs, ACPI DMA helper infrastructure, the common DW DMAC type definitions, and driver-private `dw_dma_chip_pdata` stored in device driver data.
- Uses the shared `dw_dma_filter()` logic implemented in `core.c`.

## Integration Points
- Called by both the platform and PCI wrappers when ACPI enumeration is relevant.
- Connects firmware-provided ACPI DMA references to the generic DMA Engine channels registered by the shared core.

## Risks
- The filter reconstructs both `src_id` and `dst_id` from the same ACPI `slave_id`, which is correct for the simple ACPI binding here but assumes symmetric wiring.
- Driver-data corruption or mismatch in `m_master` / `p_master` values would break ACPI channel translation silently.

## Test/Build Signals
- Build success under `CONFIG_ACPI` is the first signal.
- Runtime validation comes from successful ACPI DMA client lookups and the absence of `could not register acpi_dma_controller` probe errors.
