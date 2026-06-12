# Research: sources/linux/drivers/net/wireless/ath/ath6kl/sdio.c

## Purpose
`sdio.c` is the SDIO HIF transport implementation for ath6kl. It binds SDIO device IDs, configures the function and mailbox geometry, implements synchronous/asynchronous reads and writes, scatter-gather transfers, BMI and diagnostic access, IRQ handling, suspend/resume policy, and core attach/detach.

## Important APIs/Data Structures
- `struct ath6kl_sdio` stores the `sdio_func`, free bus-request pool, DMA bounce buffer, scatter request pool, IRQ state, async write work, and backpointer to `struct ath6kl`.
- `ath6kl_sdio_ops` fills `struct ath6kl_hif_ops` with SDIO implementations for read/write, IRQ, scatter, suspend/resume, diag, BMI, power, and stop.
- `ath6kl_sdio_read_write_sync()` performs aligned/bounced SDIO I/O through `ath6kl_sdio_io()`.
- `ath6kl_sdio_write_async()` queues bus requests to `ath6kl_sdio_write_async_work()`.
- Scatter helpers allocate `hif_scatter_req` objects and issue either MMC scatter requests or virtual scatter through a linear DMA buffer.
- BMI helpers (`ath6kl_sdio_bmi_credits()`, `ath6kl_sdio_bmi_write()`, `ath6kl_sdio_bmi_read()`) synchronize mailbox bootloader traffic.
- `ath6kl_sdio_probe()` and `ath6kl_sdio_remove()` bind/unbind the transport with ath6kl core.

## Control Flow
Probe allocates transport state, DMA buffer, locks/lists/workqueue items, creates ath6kl core, assigns HIF type/ops and BMI size, sets mailbox geometry, configures SDIO block/IRQ mode, and calls `ath6kl_core_init()` with mailbox HTC. Normal synchronous I/O claims the SDIO host, applies mailbox end-address fixups for writes, chooses byte/block fixed/incremental operations, logs/traces, and releases the host. Asynchronous writes allocate a bus request, queue work, perform sync/scatter transfer, then call HIF completion.

IRQ enable claims SDIO IRQ; the IRQ handler releases the host, runs the HIF bottom-half interrupt handler, reclaims the host, and wakes waiters. Suspend first attempts WOW, then deep sleep with keep-power flags, then cut-power fallback. Resume reconfigures SDIO if power was cut and delegates cfg80211 resume. Remove stops tx/rx, cancels async work, cleans core, and frees buffers.

## Dependencies
The file depends on Linux MMC/SDIO APIs, ath6kl HIF/core/cfg80211/debug/trace headers, mailbox constants from HIF definitions, target diagnostic window registers from `target.h`, and HTC scatter contracts. It calls `ath6kl_core_create/init/cleanup/destroy()`, `ath6kl_hif_intr_bh_handler()`, and completion callbacks provided by higher layers.

## Integration Points
- `init.c` consumes SDIO HIF ops for power-on, BMI upload, diag writes, scatter cleanup, and power-off.
- `txrx.c` and HTC layers consume scatter capabilities and async completion paths.
- `trace.h` tracepoints record normal and scatter SDIO transfers.
- PM callbacks deliberately keep MMC from removing the function while cfg80211 suspend/resume handles device state.
- Module firmware declarations advertise supported AR6003/AR6004 SDIO firmware assets.

## Risks
SDIO mailbox address fixups and BMI credit/lookahead polling are hardware-sensitive; off-by-one or timeout changes can break boot. Bounce-buffer use is serialized by a mutex, but async paths and scatter cleanup require careful completion ownership. `ath6kl_sdio_cleanup_scatter()` notes a FIXME about canceled completions, and `ath6kl_sdio_stop()` warns if scatter queue depth is unexpected. Suspend fallback clears host keep-power flags manually, which is sensitive to MMC host behavior. IRQ disable waits for in-flight handler state and can be interrupted.

## Test/Build Signals
Build signals include `module_sdio_driver()` registration, SDIO ID table compilation, and firmware declarations. Runtime signals include probe logs, successful 4-bit async IRQ configuration, block-size setup, BMI credit acquisition, WMI boot completion through `init.c`, tracepoint output for SDIO transfers, and suspend mode transitions. Failure signals include SDIO enable/config errors, BMI communication timeout, RX lookahead FIFO empty, scatter allocation fallback/failure, IRQ claim/release failures, and async cancellation warnings.
