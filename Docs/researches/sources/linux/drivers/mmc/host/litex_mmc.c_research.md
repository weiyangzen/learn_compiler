# Research: sources/linux/drivers/mmc/host/litex_mmc.c

## Purpose
This file implements the LiteX LiteSDCard host driver. It connects the MMC core to LiteX SD PHY/core/reader/writer/IRQ register blocks, performs command and data transfers through LiteX DMA engines, injects an early SD bus-width command because the hardware only supports 4-bit mode, and supports either IRQ-assisted completion or polling.

## Important APIs/Data Structures
- Register constants describe LiteX PHY, core, block-to-memory, memory-to-block, and IRQ CSR regions.
- `struct litex_mmc_host` stores MMIO pointers, DMA bounce buffer, completion, IRQ, reference/current clock rates, cached response words, RCA, and bus-width/application-command state.
- `litex_mmc_send_cmd()` is the central command helper, programming command registers, waiting for command/data events, reading responses, and polling DMA completion.
- `litex_mmc_do_dma()` chooses direct single-SG DMA when possible, otherwise uses a coherent bounce buffer.
- `litex_mmc_ops` exposes card-detect, request, and IOS callbacks.

## Control Flow
Probe allocates an MMC host, reads the reference clock, enables 64-bit DMA addressing, allocates a coherent bounce buffer, maps named LiteX resources, disables DMA engines, initializes completion/IRQ support, configures voltage and MMC capabilities, forces 4-bit data capability, and registers the host. Request handling checks card presence, optionally sends an SBC command, injects `APP_CMD` plus `SET_BUS_WIDTH` before the first data transfer, prepares reader or writer DMA, sends the main command with retries, reads the response, optionally sends stop, unmaps DMA, copies bounce-buffer data for reads, and completes the request. The IRQ handler handles card-detect changes and command-done completion wakeups.

## Dependencies
- Linux MMC host/core/SD command definitions, DMA mapping, completions, IRQ, clocks, platform device, I/O polling, and LiteX CSR accessors.
- Device tree resources are expected by name: `phy`, `core`, `reader`, `writer`, and optionally `irq`.
- The driver depends on LiteSDCard behavior that only supports 4-bit SD cards and excludes SDIO/MMC through `MMC_CAP2_NO_SDIO` and `MMC_CAP2_NO_MMC`.

## Integration Points
- MMC core request and IOS flows are exposed through `litex_mmc_ops`.
- Card-detect can be interrupt-driven through the LiteX IRQ block or fall back to `MMC_CAP_NEEDS_POLL`.
- DMA mapping integrates with the Linux DMA API while LiteX reader/writer engines consume physical addresses programmed into their CSRs.
- The driver snoops application command state and RCA to issue bus-width setup earlier than the generic MMC sequence.

## Risks
- Early ACMD6 injection is hardware-specific and stateful; incorrect `app_cmd`, RCA, or card-removal handling can desynchronize command flow.
- Direct DMA is used only when the request maps to one contiguous segment; all other paths depend on bounce-buffer sizing and copy correctness.
- The default MMC request size is inherited from core defaults and the bounce buffer is `max_req_size * 2`, so capability changes must keep buffer sizing consistent.
- IRQ waiting has no timeout around `wait_for_completion()`; correctness depends on the command-done IRQ being delivered when IRQ mode is selected.
- The driver assumes 4-bit SD-only media and deliberately masks unsupported host capabilities.

## Test/Build Signals
- Build coverage requires LiteX accessors, MMC core, DMA mapping, clock, platform, and interrupt APIs.
- Probe warns when IRQ is missing or unusable and switches to polling.
- Runtime error signals include command event errors, data event errors, DMA timeout, failed bus-width setup, and card-detect interrupts.
