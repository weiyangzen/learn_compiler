# Research: sources/linux/drivers/spi/spi-pxa2xx-platform.c

## Purpose

This file is the platform/ACPI/OF glue driver for the shared PXA2xx SSP SPI core. It builds or retrieves `pxa2xx_spi_controller` data, initializes an `ssp_device` from platform resources when needed, handles runtime PM setup, and delegates controller registration/removal to the shared core.

## Important APIs/data structures

- `pxa2xx_spi_init_ssp()` maps MMIO, obtains the SSP clock, gets the platform IRQ, stores SSP type, and derives port ID from ACPI UID if present.
- `pxa2xx_spi_ssp_request()` requests an already-enumerated PXA SSP device with managed cleanup through `pxa_ssp_free()`.
- `pxa2xx_spi_init_pdata()` creates `struct pxa2xx_spi_controller` from platform data, OF match data, ACPI/device properties, and optional LPSS private-memory hints.
- `pxa2xx_spi_platform_probe()` initializes runtime PM and calls `pxa2xx_spi_probe()`.
- `pxa2xx_spi_platform_remove()` resumes the device, calls `pxa2xx_spi_remove()`, and disables runtime PM.

## Control flow

Probe first checks for board-supplied platform data. If none exists, it calls `pxa2xx_spi_init_pdata()`, which may use an existing `ssp_device`, OF match data, or an `intel,spi-pxa2xx-type` property to determine the SSP type. It validates the type, allocates controller data, sets DMA defaults, reads `"num-cs"`, checks `"spi-slave"` for target mode, and initializes embedded SSP resources if an existing SSP was not requested.

The platform probe then requests an SSP again for already-enumerated SSP devices, otherwise uses the embedded `platform_info->ssp`. It configures runtime PM autosuspend and active state, then delegates to the shared core.

Remove gets the device active, delegates removal to the core, and disables runtime PM.

## Dependencies

The driver depends on platform resources, ACPI helpers, device property APIs, optional OF match data, clocks, runtime PM, PXA SSP allocation APIs, and the shared PXA2xx core declarations. LPSS private-memory detection is used to choose an iDMA-style DMA filter.

## Integration points

- Registered as platform driver `"pxa2xx-spi"` with `subsys_initcall()`.
- ACPI IDs include Intel LPSS-style devices such as `"80860F0E"`, `"8086228E"`, `"INT33C0"`, `"INT33C1"`, `"INT3430"`, and `"INT3431"`.
- OF match includes `"marvell,mmp2-ssp"` with `MMP2_SSP` data.
- Uses `pxa2xx_spi_pm_ops` from the shared core.
- Adds soft dependency on `dw_dmac` and imports `SPI_PXA2xx`.

## Risks

- SSP type discovery can come from several sources; missing platform data, match data, or property causes probe failure.
- The driver requests an SSP both while creating pdata and again in probe, depending on whether an SSP is pre-enumerated; lifecycle assumptions must match PXA SSP core behavior.
- DMA is enabled by default in generated pdata, but actual DMA setup may fail and fall back in the core.
- Target mode depends on `"spi-slave"` and optional `"ready"` GPIO handling in the core.

## Test/build signals

Build requires the shared PXA2xx SPI core and platform/ACPI/OF support relevant to the target. Runtime signals include successful MMIO/clock/IRQ initialization, valid SSP type selection, runtime PM enablement, and successful `pxa2xx_spi_probe()` completion.
