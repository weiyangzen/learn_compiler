# Research: sources/linux/drivers/mmc/host/sdhci.c

## Purpose

This file is the generic Secure Digital Host Controller Interface core for Linux MMC hosts. It owns the common SDHCI request engine, register programming, DMA/PIO transfer preparation, interrupt handling, timeout recovery, tuning, power/clock/bus configuration, CQE helpers, and host registration/removal. Platform and bus-specific drivers provide `struct sdhci_ops` callbacks and then call `sdhci_setup_host()` plus `__sdhci_add_host()` or the combined `sdhci_add_host()`.

## Important APIs and Data Structures

- Public host lifecycle APIs: `sdhci_alloc_host()`, `sdhci_setup_host()`, `__sdhci_add_host()`, `sdhci_add_host()`, `sdhci_cleanup_host()`, and `sdhci_remove_host()`.
- MMC callback entry points: `sdhci_request()`, `sdhci_request_atomic()`, `sdhci_set_ios()`, `sdhci_get_cd()`, `sdhci_get_ro()`, `sdhci_enable_sdio_irq()`, `sdhci_start_signal_voltage_switch()`, and `sdhci_execute_tuning()`.
- Request state is stored in `struct sdhci_host` fields declared in `sdhci.h`: `cmd`, `data_cmd`, `deferred_cmd`, `data`, `mrqs_done[]`, `pending_reset`, `data_early`, `timer`, `data_timer`, and `complete_work`.
- DMA state uses `SDHCI_USE_SDMA`, `SDHCI_USE_ADMA`, `SDHCI_REQ_USE_DMA`, `SDHCI_USE_64_BIT_DMA`, ADMA descriptor tables, optional bounce buffers, and optional external DMA channels.
- Important exported helpers include `sdhci_reset()`, `sdhci_do_reset()`, `sdhci_set_clock()`, `sdhci_enable_clk()`, `sdhci_set_power*()`, `sdhci_set_bus_width()`, `sdhci_set_uhs_signaling()`, `sdhci_prepare_dma()`, `sdhci_finish_mrq()`, `sdhci_request_done_dma()`, and CQE functions.

## Control Flow

Initialization starts when a wrapper driver allocates a host and sets MMIO, IRQ, quirks, and callbacks. `sdhci_setup_host()` reads capabilities, applies device-tree capability masks, selects SDMA/ADMA/PIO, allocates ADMA and bounce buffers, configures clocks, voltage capabilities, MMC caps, segment limits, retuning parameters, and OCR masks. `__sdhci_add_host()` creates the completion workqueue, initializes timers and waitqueues, resets and initializes hardware, requests the threaded IRQ, registers optional LED support, calls `mmc_add_host()`, and enables card detection.

Normal I/O enters through `sdhci_request()`. It checks card presence, chooses either the manual CMD23 setup command or the main command, and calls `sdhci_send_command_retry()`. `sdhci_send_command()` waits for inhibit bits, records active command/data state, sets timeouts, prepares data through internal SDMA/ADMA/PIO or external DMA, writes block and argument registers, selects transfer mode including Auto CMD12/CMD23, arms a software timer, starts external DMA if used, and writes the command register.

Interrupts enter `sdhci_irq()`. The hard IRQ reads and clears status bits, optionally lets a platform callback consume CQE/vendor interrupts, handles card insert/remove wake-thread events, dispatches command bits to `sdhci_cmd_irq()`, dispatches data bits to `sdhci_data_irq()`, handles retune and SDIO IRQ signaling, and decides whether completed requests can finish immediately or must be deferred to the IRQ thread. `sdhci_thread_irq()` drains completed requests, retries deferred commands, and reports card events/rescans. `sdhci_complete_work()` also drains deferred completions through `sdhci_request_done()`.

Data completion flows through `__sdhci_finish_data_common()` and `__sdhci_finish_data()`. Errors can trigger command/data resets immediately or mark `pending_reset` so reset happens before final completion. Multi-block transfers may require a manual stop command unless Auto CMD12/CMD23 or command-during-transfer rules avoid it. DMA unmapping and bounce-buffer copyback happen in `sdhci_request_done_dma()`.

Clock/power/IOS changes enter `sdhci_set_ios()`, which handles power-off reinitialization, clock changes, regulator or native power programming, bus width, high-speed and UHS signaling bits, preset values, and clock re-enable sequencing. Tuning is split between generic SDHCI register-driven tuning (`sdhci_start_tuning()`, `__sdhci_execute_tuning()`, `sdhci_end_tuning()`) and platform-specific `platform_execute_tuning`.

## Dependencies

The file depends on Linux MMC core types and callbacks, scatterlist and DMA mapping APIs, dmaengine for optional external DMA, runtime PM, regulators, OF properties, LED class support, timers/workqueues, IRQ APIs, and MMIO helpers. It directly includes `sdhci.h`; platform-specific integration typically also uses `sdhci-pltfm.h` outside this file.

## Integration Points

- Platform drivers provide `struct sdhci_ops` for clock, reset, power, IRQ, tuning, DMA, voltage switching, register access, and request-completion customization.
- The MMC core calls the `mmc_host_ops` copied into each `struct sdhci_host` by `sdhci_alloc_host()`.
- CQE-capable platform drivers can pair `sdhci_cqe_enable()`, `sdhci_cqe_disable()`, and `sdhci_cqe_irq()` with `cqhci`.
- Device-tree properties `sdhci-caps` and `sdhci-caps-mask` alter capabilities; regulators and GPIO card-detect/write-protect are consumed through MMC helpers.
- PM wrappers call `sdhci_suspend_host()`, `sdhci_resume_host()`, `sdhci_runtime_suspend_host()`, and `sdhci_runtime_resume_host()`.

## Risks

The main risks are ordering and concurrency bugs around `host->lock`, IRQ thread completion, deferred commands, timers, and `mrqs_done[]`. DMA paths are sensitive to alignment, descriptor sizing, bounce-buffer size, 64-bit masks, and external DMA fallback. Reset behavior varies by quirk, so adding or changing quirks can alter error recovery. Timeout handling can switch between hardware and software timeouts; incorrect `timeout_clk` or clock programming can cause premature or missing timeouts. Card removal during transfer, CQE recovery, and tuning failures all rely on careful state cleanup.

## Test/Build Signals

Build coverage requires `CONFIG_MMC_SDHCI`, with optional branches for `CONFIG_PM`, `CONFIG_LEDS_CLASS`, `CONFIG_MMC_SDHCI_EXTERNAL_DMA`, and `CONFIG_MMC_SDHCI_IO_ACCESSORS`. Useful runtime signals are the probe log indicating whether ADMA, SDMA, external DMA, or PIO is in use; register dumps from `sdhci_dumpregs()` on timeouts/unexpected IRQs; MMC retuning success/failure logs; and error counters updated through `mmc_debugfs_err_stats_inc()`. Regression testing should cover PIO, SDMA, ADMA, card insertion/removal, suspend/resume, voltage switching, tuning modes, and error injection for timeouts and CRC/ADMA faults.
