# Research: sources/linux/drivers/mtd/hyperbus/hbmc-am654.c

## Purpose
This platform driver supports the TI AM654 HyperBus Memory Controller. It maps a HyperFlash child resource, optionally selects a mux, provides controller operations to the HyperBus core, and accelerates large reads with DMA when possible.

## Important APIs/Data Structures
- `struct am654_hbmc_priv` owns the `hyperbus_ctlr`, `hyperbus_device`, and optional mux control.
- `struct am654_hbmc_device_priv` stores DMA completion, physical base, controller pointer, and RX DMA channel.
- `am654_hbmc_calibrate()` uses CFI query commands to validate/tune access.
- `am654_hbmc_dma_read()` performs DMA memcpy from HyperBus memory to RAM.
- `am654_hbmc_read()` chooses DMA for large reads and `memcpy_fromio()` fallback otherwise.
- `am654_hbmc_ops` supplies `calibrate` and `copy_from` to the HyperBus core.

## Control Flow
Probe gets the first child node as the HyperBus device, translates its resource, selects a mux when present, ioremaps the resource, fills controller/device pointers, allocates private DMA state, optionally requests a memcpy DMA channel, then calls `hyperbus_register_device()`. Reads through the map call `am654_hbmc_read()`, which tries DMA for buffers and lengths that are suitable and falls back to MMIO copy. Remove unregisters the HyperBus device, deselects the mux, releases DMA, and drops the child node reference.

## Dependencies
- HyperBus core and CFI helpers.
- Platform/OF address APIs, mux consumer API, DMAengine, completions, and MMIO mapping.
- Device tree compatible `"ti,am654-hbmc"` and a HyperFlash child resource.

## Integration Points
- Registers a `hyperbus_device` that `hyperbus-core.c` probes as CFI HyperFlash.
- Optional `mux-controls` property selects the controller path before mapping/registering.
- DMA channel use is opportunistic and transparent to MTD users.

## Risks
- DMA is rejected for stack buffers, invalid virtual addresses, or missing channels, so performance depends on caller buffer type.
- DMA timeout uses `len + 1000` milliseconds, which scales directly with transfer size.
- Probe assumes a first child node exists before converting its address resource.
- Calibration success is interpreted through repeated CFI query passes; marginal hardware timing could fail registration.

## Test/Build Signals
- Probe errors include resource conversion, mux selection, ioremap, DMA defer, and HyperBus registration failures.
- Runtime large reads should use DMA when a channel is available; small or unsuitable reads fall back to MMIO.
- Build requires `CONFIG_HBMC_AM654` and the HyperBus framework.
