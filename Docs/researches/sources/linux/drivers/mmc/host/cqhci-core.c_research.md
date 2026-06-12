# Research: sources/linux/drivers/mmc/host/cqhci-core.c

## Purpose

Implements the generic Command Queue Host Controller Interface (CQHCI) engine for MMC hosts. It provides the `mmc_cqe_ops` implementation used by CQE-capable host drivers, builds task/link/transfer descriptors, rings CQHCI doorbells, handles CQHCI interrupts, and coordinates halt/recovery after command queue errors or request timeouts.

## Important APIs and Data Structures

- `struct cqhci_slot` tracks the active `mmc_request` per hardware tag plus completion/error flags such as `CQHCI_EXTERNAL_TIMEOUT`, `CQHCI_HOST_CRC`, and `CQHCI_COMPLETED`.
- `cqhci_init()` attaches a `struct cqhci_host` to `mmc->cqe_private`, installs `cqhci_cqe_ops`, allocates slot state, initializes crypto support, locks, and wait queues.
- `cqhci_pltfm_init()` maps the named `"cqhci"` MMIO resource for platform drivers that expose a CQHCI register window.
- `cqhci_irq()` is exported for host IRQ handlers to acknowledge CQHCI status, complete task notifications, and trigger recovery on response/data/crypto errors.
- `cqhci_set_tran_desc()` is exported so host-specific CQHCI integrations can reuse the standard transfer descriptor encoding.
- `cqhci_cqe_ops` supplies `.cqe_enable`, `.cqe_disable`, `.cqe_request`, `.cqe_post_req`, `.cqe_off`, idle wait, timeout, and recovery hooks to the MMC core.

## Control Flow

Enable begins in `cqhci_enable()`, which validates `card->ext_csd.cmdq_en`, records the card RCA, allocates descriptor tables with `cqhci_host_alloc_tdl()`, and calls `__cqhci_enable()`. Enabling programs CQHCI configuration, task descriptor base addresses, send-status RCA, clears halt state, lets host-specific ops run, then enables CQHCI interrupts.

Request submission enters `cqhci_request()`. It re-enables CQHCI after resume if necessary, prepares either a data task descriptor plus scatter-gather transfer descriptors or a direct-command descriptor in the DCMD slot, records the request in `cq_host->slot[tag]`, increments `qcnt`, and writes the corresponding bit to `CQHCI_TDBR`.

Interrupt handling in `cqhci_irq()` acknowledges `CQHCI_IS`, routes error status to `cqhci_error_irq()`, reads and clears `CQHCI_TCN` for task completions, calls `cqhci_finish_mrq()` for each completed tag, and wakes waiters for idle, task-clear, and halt-complete conditions. Recovery uses `cqhci_recovery_start()` to halt and disable the CQE path, then `cqhci_recovery_finish()` to halt again, clear tasks, toggle `CQHCI_ENABLE`, complete outstanding requests with synthesized errors, and re-enable interrupts.

## Dependencies

The file depends on Linux MMC core types and helpers (`mmc_host`, `mmc_request`, `mmc_cqe_request_done`, error stats), DMA mapping APIs, coherent DMA allocation, scatterlists, wait queues, spinlocks, and CQHCI register definitions from `cqhci.h`. It also calls `cqhci_crypto_init()` and `cqhci_crypto_prep_task_desc()` from `cqhci-crypto.h`.

## Integration Points

Host drivers provide `struct cqhci_host_ops` callbacks for register access, host-specific enable/disable sequencing, DCMD descriptor updates, and nonstandard transfer descriptor layouts. The MMC core reaches this file through `mmc->cqe_ops`; host IRQ handlers reach it by calling `cqhci_irq()` after translating any vendor command/data error conditions.

## Risks

Descriptor geometry is sensitive to `dma64`, `CQHCI_TASK_DESC_SZ_128`, `CQHCI_QUIRK_SHORT_TXFR_DESC_SZ`, and `mmc->max_segs`; mistakes here corrupt hardware DMA descriptors. Recovery depends on careful locking around `qcnt`, `slot[]`, and `recovery_halt`, and completions are deliberately suppressed while recovering. Crypto support forces 128-bit task descriptors, so changing descriptor size policy can break inline encryption. This source snapshot also contains duplicated lines around a debug print and `pre_enable` call, which are build-review signals if this tree is meant to compile as-is.

## Test and Build Signals

Useful build coverage includes `CONFIG_MMC_CQHCI`, optional `CONFIG_MMC_CRYPTO`, 32-bit and 64-bit DMA hosts, and hosts with/without `MMC_CAP2_CQE_DCMD`. Runtime signals include CQHCI version logs, descriptor allocation failures, doorbell set warnings, timeout register dumps, `MMC_ERR_CMDQ_*` debugfs counters, and successful request completion through `mmc_cqe_request_done()`.
