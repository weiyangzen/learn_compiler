# Research: sources/linux/drivers/mmc/host/loongson2-mmc.c

## Purpose
This file implements the Loongson-2K SD/SDIO/eMMC host driver for several SoC variants. It programs the Loongson MMC register set through regmap, supports SDIO IRQs, regulator and clock setup, external DMA for LS2K0500/1000, internal descriptor DMA for LS2K0300/2000, and variant-specific workarounds for command/data ordering and hardware defects.

## Important APIs/Data Structures
- Register and bitfield constants cover command, response, data, interrupt, DLL, bus mode, and internal DMA descriptor registers.
- `enum loongson2_mmc_state` tracks command sent, response finished, transfer finished, combined response/data completion, finalization, and idle state.
- `struct loongson2_dma_desc` is the packed internal DMA descriptor format with low/high next-descriptor and memory address fields.
- `struct loongson2_mmc_host` stores the active request, regmap, resource, clock, DMA descriptor buffer/channel, stop-command state, bus width, spinlock, and selected platform data.
- `struct loongson2_mmc_pdata` supplies variant flags, regmap config, data-reorder hook, timeout workaround, DMA setup, DMA prepare, and DMA release callbacks.

## Control Flow
Probe allocates the MMC host, selects match data, maps/registers the MMIO regmap, obtains clock information, installs a threaded IRQ, enables a 64-bit DMA mask, initializes the variant DMA path, configures MMC limits, parses regulators/DT, and registers the host. Requests optionally drop the LS2K0300 CMD48 quirk, set `host->mrq`, prepare data/DMA, apply a data-timeout workaround, and issue the command. The hard IRQ handles SDIO IRQs, checks command and data completion/error bits under a spinlock, updates the state machine, runs variant data reordering before finalization, and wakes the thread. The threaded IRQ unmaps DMA, waits for DMA completion if needed, reads responses, clears command registers, sends a stop command when required, computes `bytes_xfered`, clears host state, and completes the request.

## Dependencies
- Linux regmap, platform, OF match data, clock, DMA engine, coherent DMA, MMC core/SD/SDIO definitions, slot GPIO, regulator, bitfield, and bit-reversal helpers.
- External DMA variants require a second MMIO resource for DMA routing and an `"rx-tx"` DMA channel.
- Internal DMA variants require a coherent PAGE_SIZE descriptor area and 64-bit DMA address programming.

## Integration Points
- `loongson2_mmc_ops` provides MMC core request, IOS, GPIO card-detect/write-protect, SDIO IRQ enable, and SDIO IRQ acknowledge hooks.
- Variant data tables map OF compatibles to regmap ranges, DMA mode, data-reorder rules, CMD48 behavior, and TXFULL timeout workaround.
- SDIO IRQ handling calls `sdio_signal_irq()` and uses `MMC_CAP2_SDIO_IRQ_NOTHREAD` when the core advertises SDIO IRQ capability.
- Regulators and clock-frequency properties supply power and clock limits for DT and ACPI-like configurations.

## Risks
- The state machine combines command and data interrupts; incorrect ordering can complete a request before DMA completion or response availability.
- Some commands require byte-order or bit-reversal fixes after DMA, and missing those hooks corrupts protocol-visible data.
- Internal DMA descriptors are allocated as one page while `mmc->max_segs` is limited to 1, so increasing segment count requires descriptor capacity review.
- The LS2K0300 CMD48 quirk silently completes without issuing the command, which is intentional but fragile if command semantics change.
- The LS2K2000 write timeout workaround polls TXFULL for only a short window and ignores the poll return, so residual hardware timing issues may surface as data timeouts.

## Test/Build Signals
- Build coverage depends on regmap MMIO, DMA engine/coherent DMA, MMC/SD/SDIO, regulator, GPIO slot helpers, and OF match data.
- Runtime test signals include SDIO IRQ delivery, RX/TX CRC errors, command/data timeout interrupts, internal versus external DMA operation, DLL mode setup for DDR timings, and variant-specific reorder correctness for ACMD13/22/51, CMD30, and SD_SWITCH.
