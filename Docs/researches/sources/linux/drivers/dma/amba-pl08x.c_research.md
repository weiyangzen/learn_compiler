# Research: sources/linux/drivers/dma/amba-pl08x.c

## Purpose
`amba-pl08x.c` is a large DMAengine driver for ARM PrimeCell PL080/PL081 and close derivatives such as Samsung PL080S, Nomadik variants, and Faraday FTDMAC020. It multiplexes many logical DMA requests onto a smaller set of physical channels and supports both memcpy and slave/cyclic transfers.

## Important APIs/Data Structures
- Variant/config model:
  - `struct vendor_data`
  - `struct pl08x_driver_data`
  - variant tables `vendor_pl080`, `vendor_pl081`, `vendor_pl080s`, `vendor_nomadik`, `vendor_ftdmac020`
- Execution model:
  - `struct pl08x_phy_chan`
  - `struct pl08x_dma_chan`
  - `struct pl08x_txd`
  - `struct pl08x_sg`
- Key methods:
  - `pl08x_prep_dma_memcpy()`
  - `pl08x_prep_slave_sg()`
  - `pl08x_prep_dma_cyclic()`
  - `pl08x_issue_pending()`
  - `pl08x_dma_tx_status()`
  - `pl08x_pause()` / `pl08x_resume()` / `pl08x_terminate_all()`
  - `pl08x_irq()`
  - `pl08x_probe()`

## Control Flow
- Probe requests AMBA resources, maps MMIO, loads platform or DT data, creates an LLI DMA pool, requests IRQs, initializes physical channel register views, creates virtual memcpy channels and optional slave channels, then registers one or two DMAengine devices.
- Transfers are described as `pl08x_txd` objects containing a scatterlist-like list of `pl08x_sg` segments plus an allocated LLI table from the DMA pool.
- `pl08x_fill_llis_for_desc()` is the descriptor compiler: it chooses bus masters, enforces alignment, splits transfers into byte-width and wide-width chunks, emits linked LLI entries, and marks the last entry with completion semantics or wrap-around for cyclic mode.
- Virtual channels request external muxed request signals when needed, then acquire a free physical channel or move into `WAITING` state.
- IRQ completion either invokes cyclic callbacks or finalizes the active descriptor, releases mux reservations, and starts the next queued descriptor or frees/reassigns the physical channel.

## Dependencies
- AMBA bus, OF DMA, runtime PM/debugfs/seq-file helpers.
- DMAengine core plus `virt-dma`.
- Controller-specific platform data from `linux/amba/pl08x.h` and register definitions from `linux/amba/pl080.h`.

## Integration Points
- Exports `pl08x_filter_id()` for legacy channel matching.
- DT path uses `pl08x_of_xlate()` and `of_dma_controller_register()`.
- Platform data path can supply slave maps and external mux callbacks.
- Two DMAengine devices may be registered: one for memcpy and one for slave/cyclic traffic.

## Risks
- The driver has complex fairness and reassignment logic because logical channels can outnumber physical ones.
- LLI generation is alignment-sensitive and variant-specific; mistakes here can corrupt transfer layout.
- Pause/resume/terminate semantics differ for FTDMAC020 versus classic PL08x hardware.
- Secure-only Nomadik channels are permanently locked out at probe, so platform data must match reality.

## Test/Build Signals
- `CONFIG_AMBA_PL08X` enables the build and selects `DMA_ENGINE` plus `DMA_VIRTUAL_CHANNELS`.
- Runtime signals include AMBA probe logs, optional debugfs state dumps, DT DMA translation, and successful memcpy/slave/cyclic channel registration.
