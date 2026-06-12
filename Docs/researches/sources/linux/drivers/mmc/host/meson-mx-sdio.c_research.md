# Research: sources/linux/drivers/mmc/host/meson-mx-sdio.c

## Purpose
This file implements the older Meson6/Meson8/Meson8b SDIO/MMC host controller driver. It maps the controller registers, creates a child `mmc-slot` platform device for the first slot, registers a local divider clock, handles DMA-backed data transfers, uses IRQ plus timer-based command completion, and exposes MMC host operations.

## Important APIs/Data Structures
- Register macros define command argument/send/configuration, IRQ status/control, multi-slot selection, DMA address, and data length fields.
- `struct meson_mx_mmc_host_clkc` owns a fixed divide-by-two clock and a configurable divider clock.
- `struct meson_mx_mmc_host` stores the controller device, divider clock, regmap, IRQ lock, command timeout timer, slot ID, MMC host, active request/command, and sticky error.
- `meson_mx_mmc_ops` provides request, IOS, card-detect, and write-protect hooks.
- Core helpers include `meson_mx_mmc_start_cmd()`, IRQ processing/threading, `meson_mx_mmc_timeout()`, `meson_mx_mmc_slot_pdev()`, and `meson_mx_mmc_register_clk()`.

## Control Flow
Probe maps controller MMIO, creates the first available `mmc-slot` child device, allocates the MMC host on that child, initializes regmap/IRQ/timer/core clock, registers and enables the local divider clock, writes initial controller configuration, soft-resets hardware, configures MMC limits and capabilities, parses the slot node, and registers the host. Request handling maps DMA for data, stores the request, writes the DMA address when data is present, starts SBC when present or the main command otherwise, and arms a command timeout. The IRQ handler validates and acknowledges command interrupts under a spinlock, reads responses, records CRC errors, and wakes the thread. The thread deletes the timeout, unmaps DMA, records transferred bytes, starts the next command or stop command when needed, or completes the request. The timeout path disables command interrupts, records `-ETIMEDOUT`, and completes/reset-handles the request.

## Dependencies
- Linux MMC host/MMC/SDIO definitions, slot GPIO helpers, DMA mapping, regmap, clock provider, timer, IRQ, platform, OF platform child creation, and MMIO APIs.
- Device tree must contain `mmc-slot` children with a valid `reg` slot ID; only the first available slot is registered.
- The local clock provider expects a firmware clock named `clkin` as the parent of its fixed divider.

## Integration Points
- MMC core uses the child slot device as `mmc_dev(mmc)`, while controller resources and IRQs belong to the parent platform device.
- Card detect/write protect are delegated to GPIO helpers parsed from the slot node.
- Command sequencing integrates with MMC core SBC/main/stop relationships through `meson_mx_mmc_get_next_cmd()`.
- The driver shares no code with `meson-mx-sdhc-mmc.c` but serves a related older Meson controller family.

## Risks
- The driver only supports one slot despite hardware multi-slot fields; additional `mmc-slot` children are ignored with a warning.
- Data DMA rejects non-32-bit-aligned SG offset/length and only programs the first SG DMA address into the controller.
- `host->error` is sticky after IOS or DMA setup failures, which can cause subsequent requests to fail until a later path clears or overwrites it.
- Duplicate command interrupts are noted as possible and silently handled, indicating unresolved hardware or IRQ behavior.
- Timer completion races with IRQ completion are mitigated by disabling command IRQ and checking `host->cmd`, but request state remains concurrency-sensitive.

## Test/Build Signals
- Build coverage requires OF child device creation, regmap, clock provider, timer, DMA mapping, MMC, and GPIO slot support.
- Runtime signals include timeout debug logs with IRQS/ARGU, CRC error completion, unsupported bus-width errors, unaligned scatterlist errors, and warnings for multiple slot nodes.
