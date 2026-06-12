# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bcmsdh.c

## Purpose
`bcmsdh.c` implements the brcmfmac SDIO host-device interface. It registers the SDIO driver, probes/removes SDIO functions, configures block sizes and interrupts, performs backplane memory access, sends/receives packet chains, handles scatter-gather transfers, coordinates suspend/resume/WOWL, and integrates with the higher-level `sdio.c` bus core.

## Important APIs/Data Structures
- Public APIs include SDIO interrupt registration, register/memory access (`brcmf_sdiod_readl()`, `writel()`, `ramrw()`), packet IO (`recv_buf()`, `recv_pkt()`, `recv_chain()`, `send_buf()`, `send_pkt()`), abort, SG table allocation, freezer helpers, probe/remove, WOWL config, and driver register/exit.
- `struct brcmf_sdiod_freezer` tracks suspend-time freezing state with atomics, wait queue, frozen count, and completion.
- Static SDIO driver/device ID table maps Broadcom/Cypress SDIO device IDs to firmware vendors.
- Backplane window state is tracked by `sdiodev->sbwad`; SG capabilities use host limits and `sdiodev->sgtable`.

## Control Flow
- Probe ignores function 1 except for bookkeeping and initializes on function 2, allocating `brcmf_bus` and `brcmf_sdio_dev`, storing func1/func2, setting BCDC protocol, saving ACPI power flags, and calling `brcmf_sdiod_probe()`.
- `brcmf_sdiod_probe()` sets SDIO block sizes, enables function 1, attaches freezer state, invokes `brcmf_sdio_probe()`, and applies host runtime-PM/nonremovable fixups.
- Interrupt registration chooses out-of-band GPIO IRQ when platform data supports it, otherwise claims in-band SDIO IRQs for function 1 and a dummy function 2 handler.
- Packet IO sets the backplane window, translates the address, then uses single-skb SDIO calls, SG CMD53 requests, or temporary glom buffers depending on queue length and host support.
- Suspend either freezes the bus and keeps power for WOWL/non-poweroff cases or unregisters interrupts and removes the device before power-off; resume reprobes or unfreezes accordingly.

## Dependencies
- Includes Linux SDIO/MMC, PM runtime, suspend, ACPI, scatterlist, interrupt, completion, module, and cfg80211 headers.
- Depends on brcmfmac `chip.h`, `bus.h`, `debug.h`, `sdio.h`, `core.h`, and `common.h`, plus Broadcom hardware ID/shared headers.
- Calls into `brcmf_sdio_*` core functions implemented outside this work item.

## Integration Points
- Selected by `CONFIG_BRCMFMAC_SDIO` in `brcmfmac/Makefile`.
- Registers `brcmf_sdmmc_driver` with the kernel SDIO core.
- Provides bus-private `brcmf_sdio_dev` services to the brcmfmac SDIO bus core.
- Uses BCDC protocol selection by setting `bus_if->proto_type = BRCMF_PROTO_BCDC`.

## Risks
- SDIO function ordering matters: function 2 probe owns the real initialization while function 1 is referenced for host control.
- OOB IRQ paths must balance `request_irq()`, wake enable/disable, and CCCR interrupt programming; error handling after `enable_irq_wake()` failure appears to return without freeing the requested IRQ.
- Scatter-gather path manually builds MMC requests and reuses SG tables; errors can corrupt packet chains or leave stale SG entries if cleanup is missed.
- Suspend/resume behavior is split by WOWL and host power-off capability; race handling depends on freezer counters and DPC cooperation.
- The source contains duplicated lines around state assignment and the `brcmf_sdiod_probe()` signature, which should be caught by compile validation.

## Test/Build Signals
- Build with `CONFIG_BRCMFMAC_SDIO`, `CONFIG_PM_SLEEP`, and ACPI combinations.
- Runtime tests should cover supported SDIO IDs, OOB and in-band interrupts, single and glommed RX/TX, SG and non-SG hosts, broken-SG-support path, RAM read/write, card removal, suspend/resume with and without WOWL, and module unload.
