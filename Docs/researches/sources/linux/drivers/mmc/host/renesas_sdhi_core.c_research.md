# Research: sources/linux/drivers/mmc/host/renesas_sdhi_core.c

## Purpose
`renesas_sdhi_core.c` is the shared Renesas SDHI implementation layered on the TMIO MMC host core. It handles clock programming, SDBUF bus-width selection, voltage switching, SCC tuning and HS400 adjustment, request fixups, SDIO retune handling, regulator emulation for vqmmc, reset/context behavior, IRQ registration, and common probe/remove/suspend/resume for SDHI front ends.

## Important APIs and Data Structures
The core consumes `struct renesas_sdhi`, `struct renesas_sdhi_of_data`, `struct renesas_sdhi_quirks`, and `struct tmio_mmc_host`. It installs TMIO callbacks such as `clk_enable`, `clk_disable`, `set_clock`, `write16_hook`, `multi_io_quirk`, `reset`, `check_retune`, `sdio_irq`, tuning ops, and optional DMA ops. SCC helpers access tuning registers through `sd_scc_read32()`/`sd_scc_write32()`. Exported functions are `renesas_sdhi_probe()`, `renesas_sdhi_remove()`, `renesas_sdhi_suspend()`, and `renesas_sdhi_resume()`.

## Control Flow
`renesas_sdhi_probe()` allocates private state, obtains clocks/reset/pinctrl/mux resources, allocates a TMIO host, applies OF data and platform data, installs callbacks, enables the SDHI clock, optionally registers a vqmmc regulator backed by SDHI status bits, reads controller version, applies version quirks, configures SCC tuning when available, masks IRQs, requests all platform IRQs with `tmio_mmc_irq`, and calls `tmio_mmc_host_probe()`. Clock updates choose a parent rate close to the requested bus rate, then program SD card clock divider bits. Tuning runs CMD19 twice per tap, records successful taps and sampling comparisons, selects the widest valid tap window, and enables correction. HS400 setup/reset adjusts SCC and calibration state around tuning and status requests.

## Dependencies
The file depends on TMIO MMC internals, MMC core, clocks including optional `clkh` and `cd`, reset controller, runtime PM domain start, pinctrl states, mux consumer, regulators, OF regulator child nodes, platform resources/IRQs, and Renesas SDHI register definitions. DMA operation details are supplied by the caller through `tmio_mmc_dma_ops`.

## Integration Points
SYS DMAC and internal DMAC platform drivers call `renesas_sdhi_probe()` with their DMA ops and compatible-specific data. The TMIO core calls back into this file for clocking, resets, write-idle waits, tuning, retune checks, SDIO IRQ handling, and request fixups. MMC core integration includes voltage switching, card busy, HS400 hooks, and multi-IO quirks. The optional child `vqmmc-regulator` is exposed to regulator consumers while manipulating SDHI voltage bits.

## Risks
The SCC tuning path is highly hardware-specific and sensitive to tap window selection, bad-tap quirks, SDIO IRQ interactions, and HS400 calibration tables. Clock-rate rounding logic must avoid overclocking while not choosing unexpectedly low rates. `write16_hook()` waits for command/bus idle before writes; mistakes can deadlock or corrupt in-flight commands. Reset handling may need to preserve regulator state because hardware reset can change power bits. Version checks gate block-count limits, CBSY support, timeout cycles, and SCC availability.

## Test and Build Signals
Build coverage should include the core plus at least one SDHI DMA front end, TMIO MMC support, regulators, pinctrl, mux, reset, runtime PM, and OF. Probe logs should show `base at ... max clock rate ...` and warnings for unknown tuning clock rates. Runtime validation should cover SDR50/SDR104/HS200/HS400 tuning, voltage switching between default and UHS pinctrl states, SDIO IRQ retune, multi-block read quirk, reset recovery, vqmmc regulator operations, suspend/resume reset assertion/deassertion, and both DMA and non-DMA TMIO request paths.
